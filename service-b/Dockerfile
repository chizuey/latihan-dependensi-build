FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

CMD ["node", "-e", "console.log('Service B berjalan')"]