# Frontend: nginx sin root
FROM nginxinc/nginx-unprivileged:1.31-alpine
COPY --from=public.ecr.aws/awsguru/aws-lambda-adapter:1.1.0 /lambda-adapter /opt/extensions/lambda-adapter

# Parches de seguridad de Alpine
USER root
RUN apk upgrade --no-cache
USER 101

COPY nginx.conf /etc/nginx/nginx.conf
COPY sitio.conf.template /etc/nginx/templates/sitio.conf.template
COPY html/ /usr/share/nginx/html/

ENV NGINX_ENVSUBST_OUTPUT_DIR=/tmp
ENV API_URL=http://api:8000/

ARG VERSION=dev
ENV APP_VERSION=$VERSION

EXPOSE 8080
