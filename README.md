# Modelo de Base de Datos para una Clínica

Este proyecto contiene el **modelo básico de una base de datos** para gestionar la información de una clínica médica pequeña. Fue diseñado con **PostgreSQL** y tiene como fin **educativo** el demostrar relaciones y estructuras para el foro 2 de la materia de modelo de base de datos.

## 🧩 Tablas incluidas

- `pacientes`: Información básica de los pacientes (nombre, fecha de nacimiento, etc.).
- `doctores`: Lista de doctores que ofrecen servicios médicos en la clínica.
- `citas`: Registro de todas las citas médicas realizadas entre doctores y pacientes.
- `tratamientos`: Lista de tratamientos ofrecidos, con posibilidad de clasificarlos.
- `clasificaciones_tratamientos`: Clasifica los tratamientos por tipo o especialidad.
- `medicamentos`: Lista de medicamentos que pueden estar asociados a tratamientos.

## 🔗 Relaciones

- Una **cita** está relacionada con **un paciente** y **un doctor**.
- Un **tratamiento** puede tener una **clasificación**.
- Una **cita** puede implicar **uno o varios tratamientos** (en versiones más avanzadas).
- Se puede expandir para asociar medicamentos a tratamientos o a citas específicas.

## 💡 Uso

Este modelo fue generado y exportado usando **pgAdmin** desde una instalación local de PostgreSQL. Se recomienda importar el archivo `.sql` en una base de datos nueva para fines de prueba y aprendizaje.

## 📚 Objetivo

Este proyecto busca ser un ejemplo práctico para aprender sobre:

- Creación de tablas con claves primarias y foráneas.
- Relaciones uno-a-uno y uno-a-muchos.
- Modelado básico de bases de datos relacionales.

---