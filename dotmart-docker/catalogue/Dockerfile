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
ENV NODE_ENV=production \
    MONGO=true \
    MONGO_URL=mongodb://mongodb:27017/catalogue

# Image metadata
LABEL com.project="dotmart" \
      component="catalogue" \
      created_by="Karunakar"

EXPOSE 8080

# Run application as non-root
USER dotmart

ENTRYPOINT ["node"]
CMD ["server.js"]

# ================================================================
# # This is i prepared stage-1
# FROM node:20.20.0-alpine3.23 AS build 
# WORKDIR /opt/server
# COPY package.json .
# COPY *.js .
# RUN npm install
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue" 
# CMD ["node", "server.js"]

# # Stage-2
# FROM node:20.20.0-alpine3.23 
# WORKDIR /opt/server
# # Create a Group and User
# RUN addgroup -S dotmart && adduser -S dotmart -G dotmart && \
#     chown -R dotmart:dotmart /opt/server
# EXPOSE 8080
# LABEL com.project="dotmart" \
#       component="catalogue" \
#       created_by="Karunakar"
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue" 

# COPY --from=build /opt/server /opt/server
# USER dotmart
# CMD ["server.js"]
# ENTRYPOINT [ "node" ]


# FROM node:20
# WORKDIR /opt/server
# COPY package.json .
# COPY *.js .
# RUN npm install
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue" 
# CMD ["node", "server.js"]