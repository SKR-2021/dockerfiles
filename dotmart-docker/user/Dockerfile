# -------- Stage 1: Dependencies --------
FROM node:20.20.0-alpine3.23 AS build

WORKDIR /opt/server

# Copy dependency manifests first
COPY package*.json ./

# Install production dependencies
RUN npm install ci --omit=dev

# Copy application source code
COPY *.js ./


# -------- Stage 2: Runtime --------
FROM node:20.20.0-alpine3.23 AS runtime

WORKDIR /opt/server

# Create dedicated application user and group
RUN addgroup -S dotmart && \
    adduser -S dotmart -G dotmart

# Copy application files with correct ownership
COPY --from=build --chown=dotmart:dotmart /opt/server /opt/server

# Runtime environment variables
ENV MONGO="true" \
    REDIS_URL="redis://redis:6379" \
    MONGO_URL="mongodb://mongodb:27017/users" 

# Image metadata
LABEL com.project="dotmart" \
      component="catalogue" \
      created_by="Karunakar"

EXPOSE 8080

# Run application as non-root
USER dotmart

ENTRYPOINT ["node"]
CMD ["server.js"]







# FROM node:20

# WORKDIR /opt/server

# EXPOSE 8080

# COPY package.json .

# COPY *.js .

# RUN npm install

# ENV MONGO="true" \
#     REDIS_URL="redis://redis:6379" \
#     MONGO_URL="mongodb://mongodb:27017/users" 

# CMD ["node", "server.js"]