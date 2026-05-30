FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package.json and install dependencies
COPY backend/package*.json ./backend/
RUN cd backend && npm install --production

# Copy backend and public directories
COPY backend/ ./backend/
COPY public/ ./public/

# Expose application port
EXPOSE 5000

# Start the application
WORKDIR /app/backend
CMD ["node", "app.js"]
