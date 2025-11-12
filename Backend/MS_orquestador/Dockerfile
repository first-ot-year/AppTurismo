# Imagen base
FROM node:20-alpine

WORKDIR /app

# Instala deps con cache eficiente
COPY package*.json ./
RUN npm ci --omit=dev

# Copia el código
COPY . .

# Entorno de ejecución
ENV NODE_ENV=production
ENV PORT=8081

EXPOSE 8081

CMD ["npm", "start"]
