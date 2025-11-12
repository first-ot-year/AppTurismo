# ====== Build ======
FROM node:20-alpine AS builder
WORKDIR /app

# Solo package* primero para cache de dependencias
COPY package*.json ./
RUN npm ci

# Copia el resto del código
COPY . .

# Args de build para Vite (prefijo VITE_)
ARG VITE_API_BASE_URL
ARG VITE_API_URL
ARG VITE_APP_ENV
ARG VITE_TOKEN
ARG VITE_CLERK_PUBLISHABLE_KEY

# Exportar como variables de entorno para el proceso de build
ENV VITE_API_BASE_URL=${VITE_API_BASE_URL}
ENV VITE_API_URL=${VITE_API_URL}
ENV VITE_APP_ENV=${VITE_APP_ENV}
ENV VITE_TOKEN=${VITE_TOKEN}
ENV VITE_CLERK_PUBLISHABLE_KEY=${VITE_CLERK_PUBLISHABLE_KEY}

# Compila
RUN npm run build

# ====== Runtime (Nginx) ======
FROM nginx:alpine
# Copia el build de Vite
COPY --from=builder /app/dist /usr/share/nginx/html

# SPA fallback para React Router
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
