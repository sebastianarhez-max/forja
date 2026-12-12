# FORJA – Sistema de gestión de gimnasio

FORJA permite al administrador de un gimnasio gestionar clases, salas, socios, reservas y asistencia,
cobros de clases libres, membresías y la tienda.

| Carpeta | Contenido |
|---|---|
| `backend/` | Servicio REST en Java 17 + Spring Boot 3.3, Spring Security con JWT y PostgreSQL. |
| `frontend/` | Aplicación web del administrador en Angular 21. |
| `postman/` | Colección de Postman con 120 peticiones para probar el servicio. |

## Autor

**Cristhian Sebastian Arias Hernandez** – [GitHub](https://github.com/sebastianarhez-max)

Proyecto académico del curso **Arquitectura de Aplicaciones Web** (UPC, 2026), presentado como trabajo grupal.
Desarrollé el backend (Spring Boot, JWT, PostgreSQL), el frontend en Angular, el diseño de la base de datos
y la colección de Postman.

## Cómo ejecutarlo en local

### 1. Base de datos (PostgreSQL)
1. Crear la base `gimnasio_db`.
2. Ejecutar `backend/sql/gimnasio_forja_postgres.sql` (19 tablas con datos de prueba).
   Si la base ya existía sin salas, ejecutar una sola vez `backend/sql/02_migracion_salas.sql`.

### 2. Backend
```bash
cd backend
mvn spring-boot:run
```
Queda en `http://localhost:8080/url`. La conexión se configura con las variables de entorno
`DB_URL`, `DB_USER`, `DB_PASSWORD` y `JWT_SECRET` (ver `backend/README.md`).

### 3. Frontend
```bash
cd frontend
npm install
npx ng serve
```
Abrir `http://localhost:4200` e iniciar sesión con un usuario de prueba (por ejemplo `carlos` / `1234`).
La dirección del backend se cambia en `frontend/src/app/app.settings.ts`.

### 4. Pruebas con Postman
Importar `postman/FORJA_API.postman_collection.json`, cambiar la variable `baseUrl` a `http://localhost:8080`
y ejecutar primero la carpeta **00 Autenticacion**, que guarda el token para el resto de peticiones.
