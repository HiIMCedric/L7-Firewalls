# WAF: NGINX + ModSecurity v3 + OWASP Core Rule Set, listening on port 8080.
FROM owasp/modsecurity-crs:nginx

# The base image runs as an unprivileged user. root is needed to install
# packages and to configure eth1 from lab.clab.yml.
USER root

RUN apt-get update && apt-get install -y iproute2 && rm -rf /var/lib/apt/lists/*
