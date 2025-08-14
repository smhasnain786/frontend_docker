FROM nginx:alpine

# Copy React builds
COPY ../../templates/template1/build /usr/share/nginx/html/template1
COPY ../../templates/template2/build /usr/share/nginx/html/template2

# Copy nginx config
COPY nginx.conf /etc/nginx/nginx.conf
COPY templates.conf /etc/nginx/conf.d/templates.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
