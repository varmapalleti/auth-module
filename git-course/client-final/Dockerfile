
# Stage 1: Build React application using Node.js 24
FROM node:24-alpine AS build

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

# Stage 2: Serve production files using Caddy
FROM caddy:alpine

COPY --from=build /app/dist /usr/share/caddy

EXPOSE 80
