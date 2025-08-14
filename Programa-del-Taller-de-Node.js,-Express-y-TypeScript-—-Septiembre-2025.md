# Programa del Taller de Node.js, Express y TypeScript — Septiembre 2025

**Duración total:** 6 horas (3 módulos de 2 horas cada uno) 1, 8 y 13 de septiembre.

**Modalidad:** Teórico-práctico

**Autor:** Jhons Albornoz Araya

## Objetivo del taller

Que los participantes comprendan los fundamentos de Node y TypeScript. Cómo este se integra con Express para construir aplicaciones escalables.

---

## Requisitos previos para los participantes

* Conocimientos básicos de JavaScript.
* Tener instalado:

  * Node.js LTS
  * npm o yarn
  * Editor de código (VSCode recomendado)

---

## Recursos adicionales

* Documentación oficial:
  * [Node.js](https://nodejs.org/en/docs/)
  * [Express](https://expressjs.com/)
  * [TypeScript](https://www.typescriptlang.org/docs/)

---

## Módulo 1 — Fundamentos de Node.js y TypeScript (2 horas)

### Contenido teórico

* ¿Qué es Node.js?
  * Event loop y modelo asíncrono.
* Repaso breve de JavaScript moderno (ES6+):
  * Variables (`let`, `const`, `var`), funciones flecha, destructuring, spread/rest.
  * Métodos útiles (`map`, `filter`, `reduce`, `forEach`).
* Limitaciones de JavaScript en proyectos grandes.
* Introducción a TypeScript:
  * Tipado estático y tipado inferido.
  * Tipos primitivos y personalizados (`interface`, `type`, `enum`).
  * Uso básico de `tsconfig.json` y configuración recomendada para proyectos Node.
* Conceptos clave para APIs:
  * Métodos HTTP y sus usos.
  * Códigos HTTP más comunes.
  * Query params, path params, body y headers.
  * Headers importantes: `Authorization` (Bearer token), validación Captcha, Auth Basic.
* Práctica
  * Crear un proyecto Node.js con TypeScript desde cero.
  * Configurar `tsconfig.json` y scripts en `package.json` para transpilar a JS.
  * Ejemplo básico con tipos primitivos y funciones tipadas.
  * Ejecutar con `ts-node` y luego transpilar para ver diferencias.

### Cronograma
| Tiempo	| Contenido |	Tipo |	Actividad |
|---------|-----------|------|------------|
| 0:00-0:10 |	¿Qué es Node.js? |	Teórico/Práctico |	Explicación y demostración
| 0:10-0:30 |	Repaso breve de JavaScript moderno (ES6+) |	Teórico/Práctico  |	Explicación y demostración
| 0:30-0:35 |	Limitaciones de JavaScript en proyectos grandes	| Teórico/Práctico |	Explicación
| 0:35-1:00 |	Introducción a TypeScript |	Teórico/Práctico |	Explicación
| 1:00-1:30 |	Conceptos clave para APIs |	Teórico/Práctico |	Explicación y demostración
| 1:30-2:00 |	Práctica |	Teórico/Práctico | Crear proyecto

---

## Módulo 2 — Express con Node.js y TypeScript (2 horas)

### Contenido teórico

* Estructura de un proyecto con Express y TypeScript:
  * Distribución de carpetas (controllers, routes, middlewares, utils, etc).
  * Archivos clave (`app.ts`).
  * Configuraciones.
* Middlewares:
  * ¿Qué son los middlewares?.
  * Autenticación y autorización.
  * Manejo de errores (error handler centralizado).
* ¿Qué son y para qué sirven los Schemas?.
* Introducción a Axios en backend:
  * Peticiones a APIs externas.
  * Manejo de errores.
  * Cómo usar adapters y separar lógica.
* Práctica
  * Crear un endpoint GET de prueba (`/hello`).
  * Agregar validaciones simples (por ejemplo, validar query param obligatorio con schemas).
  * Configurar y probar middleware de manejo de errores.
  * Probar una llamada a una API desde un endpoint usando Axios **(API POR DETERMINAR)**

### Cronograma
| Tiempo	| Contenido |	Tipo |	Actividad |
|---------|-----------|------|------------|
| 0:00-0:20 |	Estructura de un proyecto con Express y TypeScript |	Teórico/Práctico |	Explicación y demostración
| 0:20-0:50 |	Middlewares	| Teórico/Práctico |	Explicación y demostración
| 0:50-1:20 |	¿Qué son y para qué sirven los Schemas? |	Teórico/Práctico |	Explicación y demostración
| 1:20-1:40 |	Introducción a Axios en backend |	Teórico/Práctico |	Explicación y demostración
| 1:40-2:00 |	Práctica |	Teórico/Práctico | Crear proyecto

---

## Módulo 3 — Integración con servicios reales y buenas prácticas (2 horas)

### Contenido teórico

* Uso de un arquetipo base para entornos productivos.
* Buenas prácticas en Node.js con TypeScript:
  * Nombres claros para funciones y variables.
  * Código limpio (principios SOLID básicos).
  * Configuración por entorno (variables de entorno con `.env`).
  * Uso de scripts de `npm` para proyecto.
* Creación y consumo de endpoints REST reales **(COMUNICACIÓN CON SERVICIOS REALES)**.
* Manejo avanzado de errores:
  * Errores personalizados.
  * Respuestas consistentes para el cliente.
* Práctica
  * Crear un CRUD sencillo con un servicio real o API pública **(APIS A USAR POR DETERMINAR)**.
  * Implementar validaciones en requests.
  * Integrar manejo de errores y logs.

### Cronograma
| Tiempo	| Contenido |	Tipo |	Actividad |
|---------|-----------|------|------------|
| 0:00-0:30 |	Uso de un arquetipo base para entornos productivos |	Teórico/Práctico |	Explicación y demostración
| 0:30-0:50 |	Buenas prácticas en Node.js con TypeScript	| Teórico/Práctico | Explicación y demostración
| 0:50-1:10 |	Creación y consumo de endpoints REST reales |	Teórico/Práctico | Explicación y demostración
| 1:10-1:20 |	Manejo avanzado de errores |	Teórico/Práctico |	Explicación y demostración
| 1:20-2:00 |	Práctica |	Teórico/Práctico | Crear proyecto

---
