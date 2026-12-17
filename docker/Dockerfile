FROM ghcr.io/wultra/wultra-base-images:jre-semeru-25_9@sha256:8da0b6397160638a1f2b8ff53b87493f5facf93f2a3f83b7f825710d1f90273f

# Prepare environment variables
ENV LOGBACK_CONF=/opt/logback/conf \
    APP_PATH="/app/mobile-utility-server.war" \
    HTTP_PORT=8000 \
    HEALTHCHECK_URL="http://localhost:8000/actuator/health"

# Deploy and run applications
COPY target/mobile-utility-server*.war "${APP_PATH}"

COPY ./docker/conf/logback/* $LOGBACK_CONF/
