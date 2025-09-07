# Imagen base con la versión específica de Node.js
FROM node:20.10.0

# Crear directorio de trabajo
WORKDIR /usr/src/app

# Copiar archivos de definición de paquetes y sus bloqueos
COPY package*.json ./

# Instalar dependencias
RUN npm install -f

# Si estás construyendo tu código para producción
# RUN npm ci --only=production

# Copiar el resto del código fuente de la aplicación
COPY . .

# Compilar la aplicación
RUN npm run build

# Exponer el puerto 3001
EXPOSE 3000

# Comando para ejecutar la aplicación
CMD ["npm", "run", "start:dev"]
