FROM owasp/modsecurity-crs:nginx
USER root
COPY rules/custom_rules.conf /opt/modsecurity/rules/before-crs/custom_rules.conf
RUN apt-get update && apt-get install -y iproute2 && rm -rf /var/lib/apt/lists/*