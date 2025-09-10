# Usar nginx como servidor web para servir archivos estáticos
FROM nginx:alpine

# Copiar los archivos de la aplicación al directorio de nginx
COPY . /usr/share/nginx/html/

# Exponer el puerto 80
EXPOSE 80

# Configurar nginx para escuchar en el puerto 80 (puerto por defecto)
RUN echo 'server { \
    listen 80; \
    server_name localhost; \
    root /usr/share/nginx/html; \
    index index.html; \
    location / { \
        try_files $uri $uri/ /index.html; \
    } \
}' > /etc/nginx/conf.d/default.conf

# Comando por defecto
CMD ["nginx", "-g", "daemon off;"]
