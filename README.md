# Frontend Service

Streamlit frontend for Code Raptor. This app provides the browser UI for login/register, code review, repository review, file upload, code execution, and AI release-readiness views.

## Tech Stack

- Python 3.10
- Streamlit
- streamlit-ace
- Requests
- Pillow

## Service Dependencies

The frontend calls the other Code Raptor services over HTTP:

| Variable | Default for local run | Purpose |
| --- | --- | --- |
| `AUTH_SERVICE_URL` | `http://localhost:8001` | Login and registration |
| `EXECUTION_SERVICE_URL` | `http://localhost:8002` | Code execution |
| `AI_SERVICE_URL` | `http://localhost:8003` | AI review and image extraction |
| `REVIEW_SERVICE_URL` | `http://localhost:8004` | Saved reviews and repository review jobs |

For container or Kubernetes runs, use values like the ones in `.env.example`, where service names resolve inside the cluster or Docker network.

## Run Locally

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Start the app:

```powershell
streamlit run app.py --server.port=8501
```

Open:

```text
http://localhost:8501
```

The app uses localhost service URLs by default. If your backend services are running somewhere else, set the URLs before starting Streamlit:

```powershell
$env:AUTH_SERVICE_URL="http://localhost:8001"
$env:EXECUTION_SERVICE_URL="http://localhost:8002"
$env:AI_SERVICE_URL="http://localhost:8003"
$env:REVIEW_SERVICE_URL="http://localhost:8004"
streamlit run app.py --server.port=8501
```

## Run with Docker

Build the image:

```powershell
docker build -t frontend-service .
```

Run the container:

```powershell
docker run --rm -p 8501:8501 --env-file .env.example frontend-service
```

The Dockerfile uses a multi-stage Python build and runs the Streamlit app as a non-root user.

## Project Layout

```text
.
|-- app.py
|-- assets/
|-- Dockerfile
|-- requirements.txt
|-- .env.example
`-- .github/workflows/ci-cd.yaml
```

## CI/CD

GitHub Actions runs the frontend CI workflow on pushes and pull requests to `main`. Production release is available through manual `workflow_dispatch` with a `release_tag`.

The workflow builds and publishes the `frontend` image and updates the platform deployment Helm values through the shared reusable workflows.
