# Build
FROM node:22-bookworm-slim AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

ENV VITE_API_URL=/api

RUN npm run build

# Production
FROM nginx:stable-alpine AS production

RUN apk upgrade --no-cache

COPY nginx.conf /etc/nginx/nginx.conf
COPY --from=build /app/dist /usr/share/nginx/html

USER nginx

EXPOSE 8080

ENTRYPOINT []

CMD ["nginx", "-g", "daemon off;"]