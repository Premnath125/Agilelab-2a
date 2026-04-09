FROM nginx:alpine
# Copy both HTML and CSS files to the web server root
COPY index.html /usr/share/nginx/html/index.html
COPY style.css /usr/share/nginx/html/style.css
