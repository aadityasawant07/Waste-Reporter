# Waste Reporter (Flask)

A simple Flask web app to let users report waste with a photo + description, choose a location (manual map / GPS / optional geocoding from a landmark name), and track cleanup status. It also includes a small admin panel to update report statuses.

---

## Features

- **User report submission**
  - Upload/attach **photo evidence** (file upload and in-browser camera capture)
  - Add **description**
  - Choose **location name** + **GPS coordinates** (optional)
  - Pick **severity**: Low / Medium / High
  - **CAPTCHA** (simple math) to deter spam
- **Map view** (community waste map)
- **Track status** by **Tracking ID**
- **Admin dashboard**
  - View pending/in-progress/resolved report counts
  - Update status and optionally upload a cleanup verification Image

---

## Project Structure

- `app.py` — Flask application + SQLite DB logic
- `database.db` — SQLite database (created automatically if missing)
- `templates/` — HTML templates
- `static/`
  - `static/css/` — styles
  - `static/js/` — map JS
  - `static/images/` — icons/media
  - `static/uploads/` — uploaded report & cleanup images

---

## Setup & Run Locally

### 1) Install dependencies

```bash
pip install -r requirements.txt
```

### 2) Start the server

```bash
python app.py
```

Then open:

- User site: `http://127.0.0.1:5000/`
- Map: `http://127.0.0.1:5000/map`

The app will create/connect to `database.db` and ensure `static/uploads/` exists.

---

## Admin Panel

Admin routes:

- Login: `/admin/login`
- Dashboard: `/admin/dashboard`
- Reports list: `/admin/reports`
- Report detail/update: `/admin/report/<id>`

Default admin credentials in `app.py`:

- **username**: `admin`
- **password**: `admin`

> Note: These are hardcoded for demo/testing.

---

## Database

SQLite table: `reports`

Fields include:

- `id` (TEXT, primary key)
- `description`
- `location_name`
- `severity` (Low/Medium/High)
- `latitude`, `longitude`
- `image_path` (uploaded evidence)
- `status` (default: `Pending`): `Pending`, `In Progress`, `Resolved`
- `cleanup_image_path` (optional)
- `created_at`, `updated_at`
- `ai_confidence` (present in schema; may not be used by current UI)

---

## How location works

On the report form you can:

- **Drag/click marker on the map** (manual selection)
- **Use current GPS** (fills hidden `latitude`/`longitude` inputs)
- **Auto-search by landmark name** using Nominatim (search limited by `countrycodes=in` in the frontend)

---

## Notes / Known Constraints

- The app uses **OpenStreetMap tiles** (and Nominatim geocoding from the browser).
- File uploads are stored under `static/uploads/`.
- CAPTCHA is a lightweight math check.

---

## Troubleshooting

- If the upload folder error occurs, ensure `static/uploads/` exists and is writable.
- If map doesn’t load, check your browser console for blocked scripts/network requests.

---

## License

Add a license file if needed. (Not specified in this repository.)
