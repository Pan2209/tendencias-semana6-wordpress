# PRÁCTICA: DESPLIEGUE DE WORDPRESS Y MYSQL MEDIANTE DOCKER COMPOSE

## 1. Título

**Implementación y despliegue de un servidor web WordPress con base de datos MySQL utilizando Docker Compose.**

## 2. Tiempo de duración

Tiempo empleado: **Pendiente de registrar (minutos).**

## 3. Fundamentos

### 3.1. Docker

Docker es una plataforma que permite desarrollar, distribuir y ejecutar aplicaciones mediante contenedores. Un contenedor es una unidad de software que incluye una aplicación y los elementos necesarios para ejecutarla, como sus dependencias y configuraciones. A diferencia de una máquina virtual tradicional, los contenedores comparten el núcleo del sistema operativo anfitrión, por lo que utilizan los recursos de manera más eficiente.

Una de las principales ventajas de Docker es que permite mantener entornos de ejecución consistentes, evitando problemas relacionados con diferencias entre sistemas operativos o configuraciones de los equipos.

### 3.2. Docker Compose

Docker Compose es una herramienta que permite definir y administrar aplicaciones compuestas por varios contenedores mediante un archivo de configuración YAML, generalmente denominado `docker-compose.yml`.

En esta práctica se utilizó para declarar dos servicios principales: WordPress y MySQL. Mediante un único archivo se especificaron las imágenes, las variables de entorno, los puertos, las redes y los volúmenes necesarios para el funcionamiento de la aplicación.

El comando `docker compose up -d` permite crear e iniciar los servicios definidos, ejecutándolos en segundo plano.

### 3.3. Contenedores y servicios

Los contenedores son instancias ejecutables de imágenes de Docker. Las imágenes contienen los componentes necesarios para iniciar una aplicación.

En el desarrollo de esta práctica se utilizaron dos imágenes:

- **MySQL 8.0:** sistema de gestión de bases de datos relacionales encargado de almacenar la información de WordPress.
- **WordPress:** sistema de gestión de contenidos que permite crear y administrar sitios web mediante una interfaz gráfica.

Cada aplicación se ejecuta en su propio contenedor, lo que permite separar sus responsabilidades y facilitar su administración.

### 3.4. Redes en Docker

Docker utiliza redes virtuales para permitir la comunicación entre los contenedores. En esta práctica se configuró una red personalizada denominada `wordpress_network`, utilizando el controlador `bridge`.

Ambos servicios se conectaron a esta red para establecer comunicación interna. WordPress utiliza el nombre del servicio `db` para localizar el servidor MySQL, mediante el puerto interno 3306.

De esta manera, la dirección de conexión configurada fue `db:3306`, sin necesidad de utilizar la dirección IP del contenedor ni publicar el puerto de MySQL en el equipo anfitrión.

### 3.5. Volúmenes y persistencia de datos

Los volúmenes de Docker permiten almacenar información fuera del ciclo de vida de los contenedores. Esto resulta importante porque los datos almacenados únicamente dentro de un contenedor pueden perderse cuando este es eliminado.

Se configuraron dos volúmenes:

- `db_data`: almacena los archivos de la base de datos MySQL en `/var/lib/mysql`.
- `wordpress_data`: conserva los archivos de WordPress en `/var/www/html`.

Gracias a esta configuración, la información puede mantenerse cuando los contenedores se detienen o se recrean, siempre que los volúmenes no sean eliminados.

### 3.6. Variables de entorno y conexión a bases de datos

Las variables de entorno permiten proporcionar parámetros de configuración a las aplicaciones sin modificar su código fuente.

Se utilizó un archivo `.env` para definir las credenciales de MySQL, incluyendo la contraseña del usuario administrador, el nombre de la base de datos y las credenciales del usuario que utiliza WordPress.

Posteriormente, estas variables se referenciaron desde `docker-compose.yml`. Así, ambos servicios utilizan los mismos valores para establecer la conexión.

### 3.7. Puertos y acceso al servidor web

La publicación de puertos permite acceder a los servicios que se ejecutan dentro de los contenedores desde el equipo anfitrión.

Para WordPress se configuró la correspondencia `8081:80`, donde el puerto 8081 corresponde al equipo local y el puerto 80 al servidor web dentro del contenedor.

Por lo tanto, la aplicación puede consultarse desde un navegador utilizando la dirección `http://localhost:8081`.

**Figura 1. Arquitectura de comunicación entre WordPress y MySQL mediante Docker Compose.**

![Figura 1](img/fig1-arquitectura.png)

## 4. Conocimientos previos

Para desarrollar esta práctica se requieren los siguientes conocimientos:

- Conceptos básicos de virtualización y contenedores.
- Conocimiento de Docker y Docker Compose.
- Manejo de comandos básicos de Linux y terminal de Windows.
- Creación, edición y administración de archivos.
- Conocimientos básicos de archivos YAML.
- Manejo de variables de entorno.
- Conceptos básicos de redes informáticas y puertos.
- Conocimientos generales sobre bases de datos relacionales.
- Manejo de navegadores web.
- Conocimientos básicos sobre sistemas de gestión de contenidos (CMS).

## 5. Objetivos a alcanzar

### Objetivo general

Implementar un entorno de servidor web utilizando Docker Compose, integrando WordPress y MySQL mediante contenedores independientes, una red virtual y volúmenes para garantizar la persistencia de la información.

### Objetivos específicos

- Crear un archivo `docker-compose.yml` para administrar los servicios de la aplicación.
- Configurar un contenedor MySQL con sus respectivas credenciales y parámetros de conexión.
- Desplegar WordPress y establecer su comunicación con el servidor de base de datos.
- Crear una red personalizada de tipo bridge para permitir la comunicación entre los contenedores.
- Configurar volúmenes para conservar los archivos de WordPress y los datos de MySQL.
- Ejecutar y administrar los servicios mediante comandos de Docker Compose.
- Verificar el acceso a WordPress desde un navegador web.
- Completar el asistente de instalación inicial y acceder al panel de administración.

## 6. Equipo necesario

- Computador personal con sistema operativo Windows.
- Docker Desktop instalado y configurado.
- Docker Engine y Docker Compose.
- Terminal de Windows o PowerShell.
- Visual Studio Code como editor de texto para los archivos YAML y de variables de entorno.
- Conexión a Internet para descargar las imágenes de Docker.
- Navegador web (Brave).
- Espacio disponible en disco para las imágenes y los volúmenes de Docker.

## 7. Material de apoyo

- Documentación oficial de Docker: https://docs.docker.com/
- Documentación oficial de Docker Compose: https://docs.docker.com/compose/
- Documentación de redes en Docker Compose: https://docs.docker.com/compose/how-tos/networking/
- Documentación de volúmenes en Docker Compose: https://docs.docker.com/reference/compose-file/volumes/
- Imagen oficial de MySQL en Docker Hub: https://hub.docker.com/_/mysql
- Imagen oficial de WordPress en Docker Hub: https://hub.docker.com/_/wordpress
- Guía de la asignatura.
- Material de estudio sobre comandos de terminal y administración de contenedores.

## 8. Procedimiento

### Paso 1. Crear la carpeta del proyecto

Desde PowerShell, dentro del directorio `D:\tendencias_tecnologicas`, se listó el contenido con `dir` y se creó una carpeta denominada `semana_6`, destinada a almacenar los archivos de configuración del despliegue. Luego se ingresó a ella con `cd`.

```powershell
mkdir semana_6
cd .\semana_6\
```

**Figura 2. Creación del directorio del proyecto `semana_6` desde la terminal.**

![Figura 2](img/fig2-directorio.png)

### Paso 2. Crear el archivo docker-compose.yml

Dentro de la carpeta `semana_6`, abierta en Visual Studio Code, se creó el archivo principal `docker-compose.yml`, encargado de definir los servicios, las redes y los volúmenes de la aplicación.

La configuración utilizada fue:

```yaml
services:
  db:
    image: mysql:8.0
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wordpress_network
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 10s
      timeout: 5s
      retries: 10

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8081:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: ${MYSQL_USER}
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
      WORDPRESS_DB_NAME: ${MYSQL_DATABASE}
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - wordpress_network

volumes:
  db_data:
  wordpress_data:

networks:
  wordpress_network:
    driver: bridge
```

En esta configuración se definieron dos servicios independientes: el primero ejecuta MySQL 8.0 y el segundo ejecuta WordPress. También se agregó una comprobación de estado (`healthcheck`) para verificar que MySQL esté disponible antes de iniciar WordPress.

**Figura 3. Creación del archivo `docker-compose.yml` con la configuración de los servicios, los volúmenes y la red.**

![Figura 3](img/fig3-docker-compose.png)

### Paso 3. Crear el archivo de variables de entorno

En la misma carpeta se creó el archivo `.env`, en el cual se definieron las credenciales necesarias para configurar el servidor MySQL.

Se utilizaron los siguientes valores:

```env
MYSQL_ROOT_PASSWORD=r00tPassw0rd
MYSQL_DATABASE=wordpress_db
MYSQL_USER=w0rdpr3ss_us3r
MYSQL_PASSWORD=w0rdpr3s5.$
```

Estas variables permiten establecer la contraseña del administrador, crear la base de datos y definir el usuario que utilizará WordPress para conectarse. Docker Compose las lee automáticamente y las sustituye en los marcadores `${...}` del archivo `docker-compose.yml`.

**Figura 4. Creación del archivo `.env` con las variables de entorno.**

![Figura 4](img/fig4-env.png)

### Paso 4. Configurar la comunicación entre los servicios

Se definió una red personalizada llamada `wordpress_network`, utilizando el controlador `bridge`, y se conectaron a ella los servicios `db` y `wordpress` (secciones `networks` del archivo, visibles en la Figura 3).

La conexión de WordPress con MySQL se estableció mediante la variable:

```yaml
WORDPRESS_DB_HOST: db:3306
```

El nombre `db` corresponde al nombre del servicio MySQL y el puerto 3306 es el puerto interno utilizado por el servidor de base de datos. Esta configuración permite que ambos contenedores se comuniquen directamente dentro de la red virtual.

### Paso 5. Configurar los volúmenes

Se definieron dos volúmenes para garantizar la persistencia de la información (sección `volumes` del archivo, visible en la Figura 3).

El volumen `db_data` se vinculó con el directorio `/var/lib/mysql`, mientras que `wordpress_data` se vinculó con `/var/www/html`. De esta manera, los datos de la base de datos y los archivos de WordPress permanecen almacenados independientemente de los contenedores.

### Paso 6. Ejecutar los servicios mediante Docker Compose

Desde la terminal, dentro de la carpeta del proyecto, se ejecutó:

```powershell
docker compose up -d
```

Este comando descargó la imagen de WordPress, creó los volúmenes `semana_6_wordpress_data` y `semana_6_db_data`, creó la red `semana_6_wordpress_network` e inició los contenedores. El contenedor `wordpress_db` alcanzó el estado `Healthy` antes de que se iniciara `wordpress_app`, tal como lo establece la condición `service_healthy`.

Para comprobar el estado de los servicios se utilizó:

```powershell
docker compose ps
```

En el resultado se observa que `wordpress_app` publica el puerto `8081` del equipo hacia el puerto `80` del contenedor, mientras que `wordpress_db` solo expone sus puertos (`3306` y `33060`) dentro de la red interna, sin publicarlos en el equipo anfitrión.

**Figura 5. Ejecución de `docker compose up -d` y verificación del estado de los contenedores con `docker compose ps`.**

![Figura 5](img/fig5-compose-up.png)

### Paso 7. Acceder a WordPress y completar la instalación

Con los contenedores en ejecución, se ingresó desde el navegador a la dirección:

```text
http://localhost:8081
```

Apareció el asistente de instalación inicial de WordPress, en el que se solicitan el título del sitio, el nombre de usuario administrativo, la contraseña y el correo electrónico. Tras completar los campos, se seleccionó la opción **Install WordPress**.

**Figura 6. Pantalla inicial del asistente de instalación de WordPress, accedida desde `http://localhost:8081`.**

![Figura 6](img/fig6-instalacion-wordpress.png)

### Paso 8. Ingresar al panel de administración

Una vez finalizada la instalación, se inició sesión con las credenciales establecidas y se accedió al panel administrativo mediante:

```text
http://localhost:8081/wp-admin
```

Desde el panel es posible administrar entradas, páginas, usuarios, temas y complementos de WordPress.

**Figura 7. Panel de administración (Dashboard) de WordPress, que confirma que la instalación se completó correctamente.**

![Figura 7](img/fig7-dashboard.png)

### Paso 9. Comprobar la persistencia de los datos

Para comprobar la configuración de los volúmenes, se detuvieron y eliminaron los contenedores y la red mediante:

```powershell
docker compose down
```

Este comando elimina los contenedores y la red, pero conserva los volúmenes. Posteriormente, se iniciaron nuevamente los servicios:

```powershell
docker compose up -d
```

En esta segunda ejecución solo se crearon la red y los contenedores; los volúmenes no se volvieron a crear, lo que indica que se reutilizaron los existentes. Finalmente, se verificó su existencia con:

```powershell
docker volume ls
```

En el listado aparecen los volúmenes `semana_6_db_data` y `semana_6_wordpress_data`, junto con volúmenes de otros proyectos del equipo.

Es importante no utilizar `docker compose down -v` durante esta comprobación, porque dicho parámetro también elimina los volúmenes del proyecto.

**Figura 8. Ejecución de `docker compose down`, nuevo `docker compose up -d` y verificación de los volúmenes persistentes con `docker volume ls`.**

![Figura 8](img/fig8-persistencia.png)

## 9. Resultados esperados

Mediante el desarrollo de esta práctica se obtuvo un entorno funcional de gestión de contenidos, compuesto por dos contenedores independientes administrados mediante Docker Compose.

Los resultados verificados fueron:

1. Creación correcta de los servicios WordPress y MySQL (Figura 5).
2. Inicialización de MySQL con la base de datos y el usuario definidos en las variables de entorno, con estado `healthy` (Figura 5).
3. Comunicación interna entre WordPress y MySQL mediante la red personalizada `wordpress_network` (Figuras 3 y 5).
4. Creación de los volúmenes `db_data` y `wordpress_data` para conservar la información (Figuras 5 y 8).
5. Acceso al sitio WordPress desde el navegador mediante `http://localhost:8081` (Figura 6).
6. Finalización del asistente de instalación inicial (Figura 6).
7. Acceso al panel administrativo mediante `http://localhost:8081/wp-admin` (Figura 7).
8. Conservación de los volúmenes después de detener y recrear los contenedores sin eliminarlos (Figura 8).

## 10. Bibliografía

Docker, Inc. (s. f.). *Docker Compose overview*. Docker Documentation. https://docs.docker.com/compose/

Docker, Inc. (s. f.). *Networking in Compose*. Docker Documentation. https://docs.docker.com/compose/how-tos/networking/

Docker, Inc. (s. f.). *Define and manage volumes in Docker Compose*. Docker Documentation. https://docs.docker.com/reference/compose-file/volumes/

Docker, Inc. (s. f.). *Set environment variables within your container's environment*. Docker Documentation. https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/

Docker, Inc. (s. f.). *mysql - Official Image*. Docker Hub. https://hub.docker.com/_/mysql

WordPress, contributors. (s. f.). *WordPress - Official Image*. Docker Hub. https://hub.docker.com/_/wordpress
