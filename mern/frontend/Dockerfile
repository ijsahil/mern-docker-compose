FROM node:18.2.0

WORKDIR /app

COPY package.json /app/

RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev"]




