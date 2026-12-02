# Sistema de Gestión Académica — Backend (sistema-api)

API del Sistema de Gestión Académica de la BUAP, con Django y Django REST Framework. Es el backend del frontend [sistema-web-app](https://github.com/joseangel19tr/sistema-web-app) (Angular 16).

## Stack

- Django 5.0.2, Django REST Framework
- Python, autenticación por token
- CORS habilitado para el frontend en Vercel y para Angular local
- Base de datos SQLite en desarrollo

## Endpoints principales

- `POST /login/`, `POST /logout/` — autenticación
- `GET/POST /alumnos/`, `GET /lista-alumnos/`
- `GET/POST /maestros/`, `GET /lista-maestros/`
- `GET/POST /materias/`, `GET/PUT/DELETE /materias/<nrc>/`
- `GET/POST /admin/`, `GET /lista-admins/`, `GET /total-usuarios/`

## Cómo correrlo

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

La API queda en `http://127.0.0.1:8000`.

> Nota: este es un proyecto escolar. La clave secreta y `DEBUG = True` están en `settings.py` solo para desarrollo local; antes de usarlo en producción hay que moverlos a variables de entorno.
