FROM node:20.20.0-alpine3.23 AS build 
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue" 
CMD ["node", "server.js"]



FROM node:20.20.0-alpine3.23 
WORKDIR /opt/server
# Create a Group and User
RUN addgroup -S dotmart && adduser -S dotmart -G dotmart && \
    chown -R dotmart:dotmart /opt/server
EXPOSE 8080
LABEL com.project="dotmart" \
      component="catalogue" \
      created_by="Karunakar"
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue" 

COPY --from=build /opt/server /opt/server
USER dotmart
CMD ["server.js"]
ENTRYPOINT [ "node" ]


# FROM node:20
# WORKDIR /opt/server
# COPY package.json .
# COPY *.js .
# RUN npm install
# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue" 
# CMD ["node", "server.js"]