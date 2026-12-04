# -------- Builder stage --------
FROM python:3.9.25-alpine3.21 AS builder
WORKDIR /opt/server

# Install C/C++ build tools required by packages such as uWSGI
RUN apk add --no-cache --virtual .build-deps \
    build-base \
    linux-headers

# Copy dependency manifest first
COPY requirements.txt ./

# Install Python dependencies
RUN python -m pip install --no-cache-dir --prefix=/install -r requirements.txt


# -------- Runtime stage --------
FROM python:3.9.25-alpine3.21

WORKDIR /opt/server

# Create non-root user and group
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop

# Python runtime configuration
ENV CART_HOST="cart" \
    CART_PORT="8080" \
    USER_HOST="user" \
    USER_PORT="8080" \
    AMQP_HOST="rabbitmq" \
    AMQP_USER="roboshop" \
    AMQP_PASS="roboshop123"

# Copy installed dependencies
COPY --from=builder /install/ /usr/local/

# Copy application files with correct ownership
COPY --chown=roboshop:roboshop payment.ini ./
COPY --chown=roboshop:roboshop *.py ./

# Application port
EXPOSE 8080

# Run as none-root user
USER roboshop

CMD ["uwsgi", "--ini", "payment.ini"]




# ===============================================================

# FROM python:3.9
# EXPOSE 8080
# WORKDIR /opt/server
# COPY payment.ini .
# COPY *.py .
# COPY requirements.txt .
# RUN pip3 install -r requirements.txt 

# ENV CART_HOST="cart" \
#     CART_PORT="8080" \
#     USER_HOST="user" \
#     USER_PORT="8080" \
#     AMQP_HOST="rabbitmq" \
#     AMQP_USER="roboshop" \
#     AMQP_PASS="roboshop123"

# CMD ["uwsgi","--ini","payment.ini"]