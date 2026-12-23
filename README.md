# Image Processing Dashboard

A full-stack image processing application that uploads images, generates multiple transformations and plots, stores results in MongoDB, and caches repeated work with Redis.

## Features

- Upload an image from the React interface
- Generate a grayscale image
- Detect edges with Canny
- Apply Otsu thresholding
- Blur, invert, dilate, erode, and sharpen the image
- Generate scatter, histogram, bar, and line plots
- View or download processed results
- Download all previously uploaded raw images as a ZIP
- Deduplicate uploads using an MD5 image hash
- Cache processed results and raw-image archives in Redis

## Technology Stack

- **Frontend:** React 19, Vite, Axios, JSZip
- **Backend:** Django 5, Django REST Framework
- **Image processing:** OpenCV, Pillow, NumPy, Matplotlib
- **Storage:** MongoDB with MongoEngine and GridFS
- **Cache:** Redis
- **Containerization:** Docker Compose or Podman Compose

## Prerequisites

Install one container runtime:

- Docker Desktop or Docker Engine with Docker Compose
- Podman with Podman Compose

No separate Node.js, Python, MongoDB, or Redis installation is required when using containers.

## Quick Start

### Docker Compose

```bash
docker compose up --build
```

### Podman Compose

```bash
podman compose up --build
```

Open:

- Frontend: http://localhost:5173
- Django backend: http://localhost:8000
- Django admin: http://localhost:8000/admin/
- MongoDB: localhost:27017
- Redis: localhost:6379

Stop the application with `Ctrl+C`, or run:

```bash
docker compose down
# or
podman compose down
```

To remove the persisted MongoDB volume:

```bash
docker compose down -v
# or
podman compose down -v
```

## API Endpoints

All application endpoints are prefixed with `/backend/`.

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/backend/upload-image/` | Upload a multipart `file` field and receive a ZIP of processed images |
| `GET` | `/backend/raw-images/` | Download all uploaded raw images as a ZIP |

Example upload request:

```bash
curl -X POST \
  -F "file=@example.png" \
  http://localhost:8000/backend/upload-image/ \
  --output plots.zip
```

## Local Development Without Containers

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

MongoDB and Redis must be reachable at `mongo:27017` and `redis:6379` unless the configuration is changed. For a fully local setup outside Docker Compose, update `mongoengine.connect()` in `backend/imageapp/settings.py` and `REDIS_URL` in `backend/imageapp/settings.py`.

### Frontend

```bash
cd frontend
npm install
npm run dev -- --host
```

The frontend is available at http://localhost:5173 and expects the backend at http://localhost:8000.

## Project Structure

```text
backend/
  imageapp/       Django project settings and URL configuration
  processing/     Image-processing endpoints, models, and functions
  requirements.txt
frontend/
  src/
    api/          Axios API configuration
    components/   Upload, results, and modal components
  package.json
Compose.yaml      MongoDB, Redis, Django, and React services
```

## Notes

- MongoDB data is persisted in the `mongo_data` Docker volume.
- Django debug mode and permissive CORS settings are enabled for development.
- The upload endpoint requires a multipart file field named `file`.
