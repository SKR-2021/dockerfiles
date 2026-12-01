FROM node:20.20.0-alpine3.23
WORKDIR /opt/server
COPY package.json .
COPY *.js .
RUN npm install
ENV MONGO="true" \
    MONGO_URL="mongodb://mongodb:27017/catalogue" 
CMD ["node", "server.js"]




# FROM node:20

# WORKDIR /opt/server

# COPY package.json .

# COPY *.js .

# RUN npm install

# ENV MONGO="true" \
#     MONGO_URL="mongodb://mongodb:27017/catalogue" 

# CMD ["node", "server.js"]