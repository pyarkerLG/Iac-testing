FROM nginx:1.25-alpine

# LABEL Name="IaC Testing"
LABEL Version="1.0"
LABEL Release="Test"
LABEL Vendor="lreimer"

COPY index.html /usr/share/nginx/html

# Create a non-root user and switch to it
RUN addgroup -g 1001 -S nginx-user && \
    adduser -S -D -H -u 1001 -h /var/cache/nginx -s /sbin/nologin -G nginx-user -g nginx-user nginx-user && \
    chown -R nginx-user:nginx-user /usr/share/nginx/html /var/cache/nginx /var/run /var/log/nginx

USER nginx-user
