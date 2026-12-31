# Two small images from one file: "web" hands out the built pages, "tracks" is the program behind the song page.
FROM node:22-alpine AS build
WORKDIR /site
COPY package.json package-lock.json ./
RUN npm ci --no-audit --no-fund
COPY index.html track-requests.html script.js style.css favicon.svg tsconfig.json vite.config.ts ./
COPY images ./images
COPY src ./src
COPY scripts/postbuild.mjs ./scripts/
ARG VITE_SPACETIMEDB_HOST
ARG VITE_SPACETIMEDB_DB_NAME
ENV VITE_SPACETIMEDB_HOST=$VITE_SPACETIMEDB_HOST VITE_SPACETIMEDB_DB_NAME=$VITE_SPACETIMEDB_DB_NAME
RUN npm run build

FROM caddy:2-alpine AS web
RUN chown 1000:1000 /data /config
COPY deploy/docker/Caddyfile /etc/caddy/Caddyfile
COPY --from=build /site/dist /srv
USER 1000:1000

FROM node:22-alpine AS tracks
WORKDIR /app
COPY backend_scraper/package.json backend_scraper/index.js ./
RUN mkdir data && chown node:node data
USER node
CMD ["node", "--max-old-space-size=64", "index.js"]
