# Método Runge-Kutta de Segundo Orden (RK2)

## Descripción

Este proyecto implementa el método de Runge-Kutta de segundo orden (Heun) para resolver ecuaciones diferenciales ordinarias utilizando:

- FastAPI
- NiceGUI
- Docker
- Docker Compose

## Estructura del proyecto

```
metodo-kutta/
│
├── backend/
├── frontend/
├── docker-compose.yml
├── README.md
└── .gitignore
```

## Ejecutar el proyecto

Construir los contenedores:

```bash
docker compose up -d --build
```

Detener los contenedores:

```bash
docker compose down
```

## Backend

```
http://localhost:8000
```

Documentación:

```
http://localhost:8000/docs
```

## Frontend

```
http://localhost:8080
```

## Autor

Jeremy Gonzales
