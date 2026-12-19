# Node-Based Carpooling System

A carpooling web app made with Django. Drivers make trips, passengers request rides, and the app works out fares and detours using a map of nodes (points) and edges (roads between them). That's where the "node-based" part comes from.

It used to be live on AWS EC2 at pir8lab.me, but I've taken it down for now.

## Features
- **Drivers:** create trips and set when they're free
- **Passengers:** request a carpool and see which drivers are around
- **Fares and detours:** calculated on the fly from the node graph
- **Google login** (OAuth 2.0)
- **Admin:** uses the default Django admin for now
- **Docker:** the whole thing runs in containers

## Tech Stack
- **Backend:** Django 5.2 + Django REST Framework
- **Frontend:** Django templates (made with help from AI)
- **Database:** PostgreSQL
- **Deployment:** Docker, Gunicorn, Nginx, AWS EC2

## Run it locally
1. Clone the repo:
   ```bash
   git clone https://github.com/Lazy-Pir8/Node-Based-Carpooling-System.git
   cd Node-Based-Carpooling-System
   ```
2. Make a `.env` file in the root with your own values (`DJANGO_SECRET_KEY`, `DATABASE_NAME`, `DATABASE_USERNAME`, `DATABASE_PASSWORD`, `DATABASE_HOST`, `DATABASE_PORT`, `DEBUG`, `DJANGO_ALLOWED_HOSTS`).
3. Build and start:
   ```bash
   docker compose up --build -d
   ```
4. Run migrations and make an admin user:
   ```bash
   docker exec -it carpool_web python manage.py migrate
   docker exec -it carpool_web python manage.py createsuperuser
   ```
5. Open [http://localhost:8000](http://localhost:8000). The admin panel is at `/admin`.

## Project Structure
```text
Node-Based-Carpooling-System/
├─ carpool/    # Django settings
├─ users/      # Custom user app (drivers, passengers, login)
├─ trips/      # Trips and ride requests
├─ network/    # Nodes, edges and the graph logic
├─ nginx/      # Nginx config
├─ Dockerfile
└─ docker-compose.yml
```

## How it was deployed
- Ran on AWS EC2 with Docker, behind Nginx, served by Gunicorn
- Custom domain with HTTPS (Let's Encrypt / Certbot)
- GitHub Actions auto-deployed on every push to `main`: pull, rebuild containers, run migrations

I've turned off the CI/CD and the SSL setup since the site isn't hosted anymore. They got a bit annoying to keep running.
