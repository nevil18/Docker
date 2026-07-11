FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

FROM node:18-alpine
WORKDIR /app
COPY --from=build /app /app
EXPOSE 3001
ENV NODE_OPTIONS="--max-old-space-size=256"
CMD ["npm", "start"]

