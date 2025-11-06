# Multi-stage Dockerfile for Vite React frontend
# Builds static assets with Node and serves them with nginx.

FROM node:18-alpine AS builder
WORKDIR /app

# Allow injecting backend URL at build time (default points to in-cluster backend)
ARG REACT_APP_BACKEND_URL="http://backend:8080"
ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}

COPY package*.json ./
RUN npm ci --silent

COPY . .
RUN npm run build

FROM nginx:stable-alpine
COPY --from=builder /app/dist /usr/share/nginx/html

# Remove default nginx config if you want to provide a custom one
# COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
