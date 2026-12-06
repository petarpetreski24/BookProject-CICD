# BookProject: CI/CD and Kubernetes

A small Django app for managing books and authors, used to practise the full delivery path: containerization with Docker, local orchestration with Docker Compose, a GitHub Actions CI/CD pipeline, and deployment to Kubernetes.

> Course project at FCSE Skopje.

## What it does

The app is a simple CRUD for **authors** (name, bio) and their **books** (title, description), with list, detail, create, edit and delete pages. It's kept small on purpose, since the focus is on the infrastructure around it.

## Tech stack

| Area | Tools |
|---|---|
| App | Django, Gunicorn, PostgreSQL 13 |
| Containers | Docker, Docker Compose |
| CI/CD | GitHub Actions → Docker Hub |
| Orchestration | Kubernetes (tested on k3d), Ingress |

## CI/CD pipeline

`.github/workflows` runs on every push to `master`:

1. Install dependencies (with pip caching)
2. Run the Django tests (`python manage.py test`)
3. Build the Docker image `petarpetreski24/bookproject-cicd:latest`
4. Push it to Docker Hub
5. Post a success or failure comment on the commit

## Running with Docker Compose

Create a `.env` file in the project root:

```env
POSTGRES_USERNAME=your_db_user
POSTGRES_DATABASE=your_db_name
POSTGRES_PASSWORD=your_db_password
```

Then start the app and database:

```bash
docker-compose up
```

The app runs at http://localhost:8000 and applies migrations on startup.

## Deploying to Kubernetes

The manifests in `kubernetes/` set up a namespace, a PostgreSQL StatefulSet with a persistent volume, ConfigMaps and Secrets, the app Deployment and Service, and an Ingress.

With [k3d](https://k3d.io):

```bash
k3d cluster create bookproject -p "9000:80@loadbalancer"

cd kubernetes
kubectl apply -f namespace.yaml -f db-configmap.yaml -f db-secret.yaml -f db-pvc.yaml \
  -f db-statefulset.yaml -f db-service.yaml -f configmap.yaml -f secret.yaml \
  -f deployment.yaml -f service.yaml -f ingress.yaml

# run migrations if needed
kubectl exec -it <pod-name> -n bookproject-cicd -- python manage.py migrate
```

The app is then served at http://localhost:9000.

## Project structure

```
BookApp/          # models, views, forms, tests
BookProject/      # Django settings and URLs
templates/        # HTML templates
kubernetes/       # Kubernetes manifests
Dockerfile
docker-compose.yml
```
