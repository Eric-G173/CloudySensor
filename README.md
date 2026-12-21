# CloudySensor

A weather web app: search any city, or use your current location, to see current conditions and today's high and low, with a Fahrenheit / Celsius toggle.

**Live demo:** https://cloudysensor-1.onrender.com

<img width="679" height="862" alt="image" src="https://github.com/user-attachments/assets/105851f1-228f-4f65-bb72-1ea22c35403b" />

## Features

- Search weather by city name, or use the browser's Geolocation API
- Current temperature, "feels like," today's high and low, and a plain-English condition
- Fahrenheit / Celsius toggle
- Results update in place, with no page reloads
- Handles a sleeping backend: the page wakes the server on load and shows a status message while it starts

## How it works

CloudySensor is a static frontend plus a small Flask API.

```
Browser (index.html + weather.js)
   ├──► Open-Meteo        city search and forecast, called directly from the browser
   └──► Flask API         reverse geocoding only (coordinates → city name)
                              └──► Nominatim / OpenStreetMap
```

### Flask API

| Method | Route | Purpose |
| --- | --- | --- |
| GET | `/health` | Health check, used by the frontend to wake the server |
| GET | `/reverse-geocode?lat=&lon=` | Returns `{"city": "..."}`. 400 for missing or invalid coordinates, 404 if no city is found |

### Architecture: why API calls are split between frontend and backend

Earlier versions made every API call from the Flask backend. In production on Render's free tier, that broke: Render shares outbound IP addresses across many unrelated customers in a region, and Open-Meteo rate-limits by IP. The app was rate-limited by other tenants' traffic before a single real visitor loaded the page.

The fix:

- **Weather lookups (Open-Meteo) run entirely client-side** in `weather.js`. Each visitor's browser calls the API with its own IP instead of Render's shared one.
- **Reverse geocoding (Nominatim) stays server-side** in `geoConversion.py`, because Nominatim's usage policy asks for server-side caching and doesn't reliably support direct browser calls. It is hardened instead: results are cached by rounded coordinates (1-week TTL), requests are throttled to stay under 1 per second, and each request carries an identifying User-Agent as the policy requires.

### Cold starts

On Render's free tier the Flask service sleeps when idle. City search never touches Flask, so it works immediately. "Use Current Location" needs the backend, so the page pings `/health` on load and retries for up to about 40 seconds while showing a "waking up" message.

## Tech stack

- **Backend:** Python, Flask, Flask-CORS
- **Frontend:** JavaScript, HTML, CSS
- **APIs:** Open-Meteo (geocoding and forecast), Nominatim / OpenStreetMap (reverse geocoding)
- **Testing:** pytest
- **CI/CD:** GitHub Actions (tests on every push and pull request; push to `master` triggers a Render deploy), Dependabot

## Running locally

**Backend**

```bash
git clone https://github.com/Eric-G173/CloudySensor.git
cd CloudySensor
python -m venv env
source env/bin/activate      # Windows: env\Scripts\Activate.ps1
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
NOMINATIM_CONTACT=your-email@example.com
FRONTEND_URL=http://localhost:5500
```

`NOMINATIM_CONTACT` goes in the User-Agent, as Nominatim's policy requires. `FRONTEND_URL` is the one origin allowed by CORS and defaults to `http://localhost:5500`.

```bash
python app.py                # API on http://localhost:5000
```

**Frontend** (in a second terminal)

```bash
cd frontend
python -m http.server 5500
```

Open **http://localhost:5500** (not `127.0.0.1`, which CORS does not allow). Flask serves only the API, so the page must be served separately.

<!-- This works once index.html picks the API URL from the hostname; see the note below the file. -->

## Running tests

```bash
pytest
```

Six tests cover the health route, input validation, a successful lookup, a city-not-found response, and the reverse-geocoding function, with the network call mocked so tests never reach Nominatim.

## Known limitations

- Only today's forecast is shown (current conditions plus today's high and low).
- The geocode cache is in memory, so it resets whenever the server restarts or sleeps.
- Nominatim calls are serialized to respect its 1-request-per-second limit.
