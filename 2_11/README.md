# 2.11: My development environment

I used my own small web page from exercise 1.15, a static page served by Nginx.

## What I did
- Added `docker-compose.yaml`, which runs the official `nginx:alpine` image.
- Bind mounted the `site` folder into the container, so changes to `index.html`
  show up after refreshing the browser, without rebuilding an image.

## How to use it
1. Run `docker compose up -d`
2. Open http://localhost:8081
3. Edit `site/index.html` and refresh the page
4. Run `docker compose down` to stop

Only Git, Docker and a text editor are needed on the computer.
