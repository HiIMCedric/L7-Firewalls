# Backend: PHP 8.2.34 on Apache, listening on port 80.
# 8.2.34 is deliberately unpatched (fixed in 8.2.35). Keep it inside this lab.
FROM php:8.2.34-apache

# iproute2 provides the "ip" command that lab.clab.yml uses to address eth1.
RUN apt-get update && apt-get install -y iproute2 && rm -rf /var/lib/apt/lists/*
