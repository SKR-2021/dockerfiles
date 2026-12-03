# -------- Stage 1: Build --------
# syntax=docker/dockerfile:1
FROM maven:3.9.11 AS build
WORKDIR /opt/server

# Copy Maven dependency configuration first
COPY pom.xml ./

# Copy application source code
COPY src ./src

# Build the application and cache Maven dependencies
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -ntp clean package


# -------- Stage 2: Runtime --------
FROM eclipse-temurin:17-jre-alpine AS runtime
WORKDIR /opt/server

# Create a dedicated non-root user
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop

# Application configuration
ENV CART_ENDPOINT=cart:8080 \
    DB_HOST=mysql

# Copy only the packaged JAR with correct ownership
COPY --from=build --chown=roboshop:roboshop \
    /opt/server/target/shipping-1.0.jar ./shipping.jar

# Document application port
EXPOSE 8080

# Run as non-root user
USER roboshop

# Start Java application
ENTRYPOINT ["java", "-jar", "shipping.jar"]

# ==================================================

# FROM maven:3.9.11 AS build
# WORKDIR /opt/server
# COPY pom.xml .
# COPY src ./src
# RUN mvn clean package && \
#     mv target/shipping-1.0.jar shipping.jar

# FROM eclipse-temurin:17-jre-alpine
# EXPOSE 8080
# RUN addgroup -S roboshop && adduser -S roboshop -G roboshop
# WORKDIR /opt/server
# ENV CART_ENDPOINT="cart:8080" \
#     DB_HOST="mysql"
# COPY --from=build --chown=roboshop:roboshop /opt/server/shipping.jar .
# USER roboshop
# ENTRYPOINT ["java", "-jar", "shipping.jar"]


# FROM maven:3.9.11
# EXPOSE 8080
# WORKDIR /opt/server
# COPY pom.xml .
# COPY src ./src
# RUN mvn clean package
# RUN mv target/shipping-1.0.jar shipping.jar 
# ENV CART_ENDPOINT="cart:8080" \
#     DB_HOST="mysql"
# CMD ["java","-jar","shipping.jar"]
# # CMD ["sleep","1000"]