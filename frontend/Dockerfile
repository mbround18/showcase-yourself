# Stage 1: Build the React app
FROM node:24-alpine AS build

WORKDIR /app

COPY package.json ./
COPY package-lock.json ./

RUN npm install

COPY . .

RUN npm run build

# Stage 2: Serve the static files
FROM cgr.dev/chainguard/nginx:latest@sha256:0116459d97c4e1556bd987c32075802d49d4b64b90e4f4f0acf9c438fe20953f

COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/nginx.default.conf

EXPOSE 8080
