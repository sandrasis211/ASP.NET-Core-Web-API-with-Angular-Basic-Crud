FROM node:12
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
EXPOSE 4200
CMD ["npm","start","--","--host","0.0.0.0"]
