# **Contenerización de una Aplicación NestJS + React con Base de Datos usando Docker y Docker Compose**

## **1. Título**

**Despliegue automatizado de una aplicación full-stack con backend NestJS, frontend React en modo desarrollo y base de datos MySQL mediante Docker y Docker Compose**

## **2. Tiempo de duración**

**Tiempo estimado:** 2 horas (120 minutos)  

## **3. Fundamentos**

### **NestJS**
Nest (NestJS) es un marco para crear aplicaciones Node.js del lado del servidor eficientes y escalables. Utiliza JavaScript progresivo, está construido con TypeScript y es totalmente compatible (pero aún permite a los desarrolladores codificar en JavaScript puro) y combina elementos de OOP (Programación Orientada a Objetos), FP (Programación Funcional) y FRP (Programación Reactiva Funcional).

Bajo el capó, Nest hace uso de marcos de servidor HTTP robustos como Express (el predeterminado) y, opcionalmente, también se puede configurar para usar Fastify .

Nest ofrece un nivel de abstracción superior al de los frameworks Node.js comunes (Express/Fastify), pero también expone sus API directamente al desarrollador. Esto les da la libertad de usar la gran cantidad de módulos de terceros disponibles para la plataforma subyacente.

### **React**

React.js, comúnmente llamado simplemente React, es una biblioteca de JavaScript que se utiliza para construir interfaces de usuario. Toda aplicación web React se compone de componentes reutilizables que conforman partes de la interfaz de usuario podemos tener un componente distinto para nuestra barra de navegación, otro para el pie de página, otro para el contenido principal, etc. Entenderás mejor esto cuando lleguemos a la sección en la que tenemos que trabajar con componentes.

Tener estos componentes reutilizables facilita el desarrollo porque no tenemos que repetir el código reiterativo. Sólo tendríamos que crear su lógica e importar el componente en cualquier parte del código donde se necesite.

### **Docker Compose**

Docker Compose es una herramienta versátil que te permite definir y gestionar aplicaciones multi-contenedor de forma sencilla. Con Docker Compose, puedes describir la configuración de tu entorno de desarrollo en un archivo YAML, especificando los servicios, volúmenes y redes necesarios para tu aplicación. Luego, con un solo comando, puedes crear y ejecutar todos los contenedores definidos en tu archivo de configuración.

### **CORS**

El uso compartido de recursos entre orígenes (CORS) es un mecanismo para integrar aplicaciones. CORS define una forma con la que las aplicaciones web clientes cargadas en un dominio pueden interactuar con los recursos de un dominio distinto. Esto resulta útil porque las aplicaciones complejas suelen hacer referencia a API y recursos de terceros en el código del cliente. Por ejemplo, la aplicación puede utilizar su navegador para extraer videos de la API de una plataforma de video, utilizar fuentes de una biblioteca pública de fuentes o mostrar datos meteorológicos de una base de datos meteorológica nacional. CORS permite que el navegador del cliente compruebe con los servidores de terceros si la solicitud está autorizada antes de realizar cualquier transferencia de datos.

<p align="center"> <img src="images/1.webp" width="800px"> </p>

## **4. Conocimientos previos**

Para realizar esta práctica, el estudiante debe tener claros los siguientes temas:

- Docker: contenedores, imágenes, volúmenes, redes
- Cómo ejecutar un backend en NestJS
- Fundamentos de React y consumo de APIs
- Conexión básica a una base de datos SQL

## **5. Objetivos a alcanzar**

- Contenerizar un backend NestJS
- Contenerizar un frontend React en modo desarrollo
- Conectar ambos servicios mediante Docker
- Visualizar los datos dentro de una tabla desde el frontend
- Validar la comunicación entre contenedores

## **6. Equipo necesario**

- Computador con Windows, Linux o macOS
- Docker Desktop instalado (versión 24.x o superior)
- Terminal o línea de comandos
- Navegador web
- Conexión a internet

## **7. Material de apoyo**

- Documentación oficial de Docker
- Documentación Nest Js
- Documentación React
- Documentación MSQL
- Docker Hub: Node.js

## **8. Procedimiento**

### **Paso 1: Estructura del proyecto**

Estructura del proyecto:

```bash
/backend   → API NestJS
/frontend  → React modo desarrollo
docker-compose.yml
```

<div style="display: flex; justify-content: space-between;">
  <img src="images/figura1.png" width="48%">
  <img src="images/figura2.png" width="48%">
</div>

### Paso 2: Dockerfile para el Backend (NestJS)
Ubicado en: **backend/Dockerfile**

```bash
FROM node:22

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npx prisma generate
EXPOSE 3000
CMD ["npm", "run", "start:dev"]
```
<p align="center"> <img src="images/figura3.png" alt="Figura 1. Dockerfile del backend NestJS" width="800px"> </p>

### Paso 3: Dockerfile para el Frontend React

Ubicado en: **frontend/Dockerfile**

```bash
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5000
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

<p align="center"> <img src="images/figura4.png" alt="Figura 2. Dockerfile del frontend React" width="800px"> </p>

### Paso 4: docker-compose.yml

```bash
services:
  mysql:
    image: mysql:8.0
    command: --default-authentication-plugin=mysql_native_password
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: yop123
      MYSQL_DATABASE: seriesdb
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql

  backend:
    build: ./backend
    ports:
      - "5000:3000"          
    depends_on:
      - mysql
    environment:
      DATABASE_URL: "mysql://root:yop123@mysql:3306/seriesdb" 
      DB_HOST: mysql
      DB_USER: root
      DB_PASSWORD: yop123
      DB_NAME: seriesdb
      DB_PORT: 3306
      PORT: 3000
    volumes:
      - ./backend:/app
      - /app/node_modules
      - /app/dist

  frontend:
    build: ./frontend
    ports:
      - "3000:5173"         
    depends_on:
      - backend
    volumes:
      - ./frontend:/app
      - /app/node_modules
    environment:
      - CHOKIDAR_USEPOLLING=true

volumes:
  mysql-data:
```

### Paso 5: Ejecutar todo el entorno
```bash
docker compose up -d --build
```
Este comando:

- Construye los contenedores
- Levanta Base de datos
- Inicia backend NestJS
- Levanta frontend React
- Conecta todo automáticamente

<p align="center"> <img src="images/figura5.png" alt="Figura 3. Archivo docker-compose.yml" width="800px"> </p>

### Paso 6: Verificación

**Backend NestJS**

URL:

```bash
http://localhost:5000/series
```
Debe devolver un JSON con la información de tu entidad.

**Frontend React**

URL:

```bash
http://localhost:3000
```
Debe mostrar una tabla con los datos consumidos desde la API.

## **9. Resultados esperados**
Al finalizar la práctica, el estudiante obtiene:

- Un backend NestJS funcionando dentro de un contenedor
- Un frontend React conectado al backend
- Una interfaz visual mostrando datos reales en una tabla
- Comunicación exitosa entre múltiples contenedores
- Todo automatizado con un solo comando: docker compose up -d --build

<div style="display: flex; justify-content: space-between;">
  <img src="images/figura6.png" width="48%">
  <img src="images/figura7.png" width="48%">
</div>

## **10. Bibliografía**

* NestJS. (2024). Documentation: Overview & Fundamentals.
https://docs.nestjs.com/
* Meta. (2024). React Official Documentation.
https://react.dev/learn
* Kinsta. (2024). ¿Qué es React JS?
https://kinsta.com/es/blog/que-es-react-js/
* Docker Inc. (2024). Docker Compose Documentation.
https://docs.docker.com/compose/
* Amazon Web Services (AWS). (2024). ¿Qué es CORS (Cross-Origin Resource Sharing)?
https://aws.amazon.com/es/what-is/cross-origin-resource-sharing/