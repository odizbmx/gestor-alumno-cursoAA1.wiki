# Documentación de la API

Esta API permite gestionar cursos y alumnos mediante operaciones CRUD.

Está desarrollada con Node.js, Express y SQLite.

---

## URL base

http://localhost:3000

yaml
Copiar código

---

## Cursos

### Obtener todos los cursos
**GET** `/cursos`

---

### Crear un curso
**POST** `/cursos`

Body (JSON):
```json
{
  "nombre": "Matemáticas",
  "descripcion": "Curso de matemáticas"
}
Editar un curso
PUT /cursos/:id

Body (JSON):

json
Copiar código
{
  "nombre": "Lengua",
  "descripcion": "Curso de lengua"
}
Borrar un curso
DELETE /cursos/:id

Alumnos
Obtener todos los alumnos
GET /alumnos

Crear un alumno
POST /alumnos

Body (JSON):

json
Copiar código
{
  "nombre": "Juan",
  "email": "juan@gmail.com",
  "curso_id": 1
}
Editar un alumno
PUT /alumnos/:id

Body (JSON):

json
Copiar código
{
  "nombre": "Ana",
  "email": "ana@gmail.com",
  "curso_id": 2
}
Borrar un alumno
DELETE /alumnos/:id

yaml
Copiar código

---

## Guarda la página

Pulsa:

**Save Page**

---

