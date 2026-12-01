# Stage 1: Build Stage
FROM node:16 AS build-stage

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

# Stage 2: Production Stage
FROM node:16-slim AS production-stage

WORKDIR /app

COPY --from=build-stage /app .

EXPOSE 3000

CMD ["node", "server.js"]
