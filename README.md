
# Envoy Reverse Proxy with Docker Compose

This project demonstrates how to use Envoy as a reverse proxy to route traffic for multiple domains to different backend services, all running in Docker containers. It is similar to using Nginx as a reverse proxy, but uses Envoy for advanced routing and observability.

## What This Does

- Runs Envoy in a Docker container, listening on port 80.
- Routes requests for `mytest.com` to a backend service (simple HTTP echo server) on port 5678.
- Routes requests for `mytest2.com` to a different backend service (another HTTP echo server) on port 5678.
- Uses Docker Compose to orchestrate Envoy and the backend services.

## Prerequisites

1. **Docker and Docker Compose**

   - Install Docker Desktop (includes Docker Compose) from [https://www.docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop)
   - Or, install Docker and Docker Compose separately for your OS.

2. **Edit your hosts file**

   - Add the following lines to your hosts file so that `mytest.com` and `mytest2.com` resolve to your local machine:
     - **On Windows:**
       - Edit `C:\Windows\System32\drivers\etc\hosts` as Administrator
     - **On Linux/macOS:**
       - Edit `/etc/hosts` with sudo
   - Add:

     ```plaintext
     127.0.0.1 mytest.com
     127.0.0.1 mytest2.com
     ```

## Usage

1. Clone this repository or copy the files to a directory.
2. In that directory, run:

   ```sh
   docker-compose up --build -d
   ```

3. In your browser, visit:
   - http://mytest.com → should show "Hello from mytest.com"
   - http://mytest2.com → should show "Hello from mytest2.com"

To stop the services:

```sh
docker-compose down
```

## How It Works

- Docker maps your host's port 80 to Envoy's port 80, so all HTTP traffic goes to Envoy.
- Envoy inspects the Host header and routes requests to the correct backend service based on the domain.
- The backend services are simple echo servers, but you can replace them with your own apps.

## Customization

- Edit `envoy.yaml` to change routing rules or add more domains/services.
- Replace the backend services in `docker-compose.yml` with your own apps as needed.

## Troubleshooting

- Make sure no other service (like Nginx or Apache) is using port 80 on your host.
- Ensure Docker Desktop is running and WSL integration is enabled if using WSL.
- Double-check your hosts file changes if domains do not resolve.
