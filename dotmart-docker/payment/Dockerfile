# -------- Stage 1: Builder --------
FROM python:3.9.25-alpine3.21 AS builder
WORKDIR /opt/server

# Copy dependency manifest first
COPY requirements.txt ./

# Install Python dependencies
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt


# -------- Stage 2: Runtime --------
FROM python:3.9.25-alpine3.21 AS runtime

WORKDIR /opt/server

# Create non-root user and group
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop

# Python runtime configuration
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    CART_HOST=cart \
    CART_PORT=8080 \
    USER_HOST=user \
    USER_PORT=8080 \
    AMQP_HOST=rabbitmq \
    AMQP_USER=roboshop

# Copy installed dependencies
COPY --from=builder /install/ /usr/local/

# Copy application files with correct ownership
COPY --chown=roboshop:roboshop payment.ini ./
COPY --chown=roboshop:roboshop *.py ./

# Application port
EXPOSE 8080

# Run as non-root user
USER roboshop

# Replace with your actual application entry point
CMD ["python", "payment.py"]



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