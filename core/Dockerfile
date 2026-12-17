FROM eceasy/cli-proxy-api:v8.1.24@sha256:ddb011057561bd98f73493e8d7861814c1538d8dfac95ee94d0467a2b28615ea
ADD --checksum=sha256:d3fdd62f5d33c3fd78fd0d40d14661671789381e67be424bb6280f6b1cc9521f https://github.com/router-for-me/Cli-Proxy-API-Management-Center/releases/download/v1.29.6/management.html /CLIProxyAPI/static/management.html
ENV MANAGEMENT_STATIC_PATH=/CLIProxyAPI/static
COPY core/start.sh /usr/local/bin/start-proxy
ENTRYPOINT ["/bin/sh", "/usr/local/bin/start-proxy"]
