# WordPress + MySQL con Docker Compose

Despliegue de un servidor web **WordPress** con base de datos **MySQL 8.0** mediante contenedores independientes administrados con **Docker Compose**, usando una red virtual y volúmenes para la persistencia de datos.

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-latest-21759B?logo=wordpress&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?logo=mysql&logoColor=white)
![Estado](https://img.shields.io/badge/estado-funcional-3fb950)

## Arquitectura

![Arquitectura de la solución](informe/img/fig1-arquitectura.png)

El navegador accede a WordPress en `http://localhost:8081`. WordPress se comunica con MySQL dentro de la red interna `wordpress_network` mediante el host `db:3306`. Los datos se conservan en los volúmenes `db_data` y `wordpress_data`.

## Estructura del proyecto

```text
semana_6/
├── docker-compose.yml
├── .env.example
├── .gitignore
├── README.md
└── informe/
    ├── practica_wordpress_docker.md
    └── img/
        └── fig1 ... fig8 (.png)
```

## Requisitos

- Docker Desktop (Docker Engine + Docker Compose)
- Un navegador web
- Conexión a Internet para descargar las imágenes la primera vez

## Puesta en marcha

```powershell
# 1. Crear el archivo de variables a partir de la plantilla
copy .env.example .env

# 2. Editar .env con tus propias credenciales

# 3. Levantar los servicios en segundo plano
docker compose up -d

# 4. Ver el estado de los contenedores
docker compose ps
```

Luego abre el navegador en:

- Sitio: http://localhost:8081
- Administración: http://localhost:8081/wp-admin

## Servicios

| Servicio    | Imagen           | Contenedor     | Puertos        |
|-------------|------------------|----------------|----------------|
| `db`        | `mysql:8.0`      | `wordpress_db` | interno `3306` |
| `wordpress` | `wordpress:latest` | `wordpress_app` | `8081:80`    |

## Persistencia

| Volumen          | Ruta en el contenedor |
|------------------|------------------------|
| `db_data`        | `/var/lib/mysql`       |
| `wordpress_data` | `/var/www/html`        |

`docker compose down` detiene y elimina los contenedores y la red, pero **conserva los volúmenes**. Evita `docker compose down -v` si quieres mantener los datos.

## Informe

El informe completo de la práctica se encuentra en [`informe/practica_wordpress_docker.md`](informe/practica_wordpress_docker.md), con la Figura 1 (arquitectura) y las capturas de pantalla de los pasos (Figuras 2 a 8) en `informe/img/`.

Explicación en audio: [`audio-explicacion.ogg`](audio-explicacion.ogg).
