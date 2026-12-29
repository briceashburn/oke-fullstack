# OKE Full-Stack App

A Next.js frontend and FastAPI backend deployed to Oracle Kubernetes Engine (OKE). The backend reads records from Oracle NoSQL Cloud; NGINX Ingress routes the site and API at [briceashburn.com](https://briceashburn.com).

## Repository layout

```text
backend/                 FastAPI service and Oracle NoSQL client
frontend/                Next.js application
ingress.yaml              NGINX Ingress routes
backend/deployment.yaml   Backend Deployment and Service
frontend/deployment.yaml  Frontend Deployment and Service
quick-deploy.sh           Local image build and deployment helper
.github/workflows/        GitHub Actions build and deploy workflow
```

## Run locally

### Frontend

```sh
cd frontend
npm ci
npm run dev
```

Open <http://localhost:3000>. The project page requests the backend through `/api/hello-world`.

### Backend

```sh
cd backend
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Configure local OCI authentication before starting the service. By default, the Oracle NoSQL client reads `~/.oci/config`; `OCI_REGION` defaults to `us-chicago-1`. The client also supports `OCI_CONFIG_FILE`, `OCI_KEY_FILE`, and `OCI_COMPARTMENT_ID`. On supported OCI compute, set `USE_INSTANCE_PRINCIPAL=true` to use a resource principal instead of a local config file.

```sh
uvicorn app:app --reload --host 127.0.0.1 --port 8080
```

## API

- `GET /` — greeting
- `GET /health` — liveness status
- `GET /readiness` — readiness status
- `GET /hello-world` — query the `hello_world` NoSQL table

In the deployed app, NGINX exposes these backend routes under `/api`, for example `/api/health` and `/api/hello-world`.

## Deploy to OKE

The GitHub Actions workflow runs on pushes to `main` that change `backend/` or `frontend/`. It builds and pushes versioned Docker Hub images, then applies the matching Kubernetes manifests. Configure these GitHub repository settings before using it:

- Variable `DOCKERHUB_USERNAME`
- Secrets `DOCKERHUB_TOKEN` and `KUBE_CONFIG`

The cluster must also have the OCI credentials expected by `backend/deployment.yaml`: Kubernetes secret `oci-credentials` with keys `config` and `key`, and secret `oci-config` with key `compartment-id`. Do not commit credential files or secret values.

`quick-deploy.sh` is a local helper that builds and pushes images tagged `local-latest` and applies manifests. The deployment manifests contain `##VERSION##` image placeholders, but this helper does not replace them; use the GitHub Actions workflow or update the image tags before applying the manifests manually.
