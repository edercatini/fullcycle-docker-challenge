FROM node:18 AS builder
WORKDIR /app
COPY . .
EXPOSE 3000
ENTRYPOINT [ "sh", "-c", "npm install && npm start" ]