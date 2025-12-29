FROM node:20-alpine

WORKDIR /app

COPY IPL-prediction-app/result/package.json package-lock.json* ./
RUN npm install --production

COPY IPL-prediction-app/result/ ./

EXPOSE 80
CMD ["npm", "start"]    

