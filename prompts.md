# Registro de uso de IA — MiReceta

## Herramientas y modelos

| Herramienta | Modelo | Fase | Para qué |
|---|---|---|---|
| Claude (app de claude.ai, con navegador y herramientas) | Claude Opus 5.5 | Entrega 1: idea y documentación | Leer los requisitos del curso, proponer ideas, redactar el README (producto, arquitectura, modelo de datos, API, historias y tickets) y reorientar el proyecto. |
| Claude Code | *(por definir en la Entrega 2)* | Código | Implementación ticket a ticket con un flujo SDD (spec → arquitectura → código). |

**Contexto que se le dio al modelo:** las lecciones del Proyecto Final del curso (reglas de entrega, Lección 2), la estructura de la plantilla oficial del README y las decisiones tomadas en la conversación (stack TypeScript, historias solo en el README).

---

## 1. Descripción general del producto

**Prompt 1** — Leer los requisitos del proyecto final en la plataforma del curso:

```
en ese curso puedes buscar lo relacionado con el proyecto final
```

**Prompt 2** — Pedir ayuda guiada para la Entrega 1:

```
me puedes ayudar a hacer la primer entregar, dime pasos por hacer y hacerlo
```

Antes de redactar, el modelo preguntó por la idea, el stack, el estado del fork y dónde llevar los tickets. Respuestas: *"No, propónme opciones"*, *"TypeScript (React + Node)"*, *"No, aún no"* (fork) y *"Solo en el README"*. Propuso tres ideas. Elegí la opción 2 (MatchCV, búsqueda semántica de candidatos) y el modelo redactó una primera versión completa del README.

**Prompt 3** — Cambio de enfoque del producto:

```
puedes modificar el proyecto que escogí, opción 2, a que sea un administrador de
recetas médicas y llevar el control de un paciente de tipo personal, es decir,
digitalizar y guardar que le recetan, poder consultar por medicamente, por fechas, etc?
```

Con esto el modelo rehízo toda la documentación como **MiReceta**. Añadió por su cuenta perfiles de familiares, la confirmación humana obligatoria tras la extracción y el aviso de que la app no hace recomendaciones médicas.

**Prompt 4** — Ajustar el stack a la infraestructura que ya tengo:

```
al final el proyecto tengo que instalarlo y dar la URL para que validen su
funcionalidad como proyecto final, yo tengo un host con cpanel, mysql como BD,
y php, se puede utilizar eso para la programación del proyecto?
```

```
la versión de php si tengo la 8.2, de MySql la versión es 8.0.37, lo que no
tengo es node.js, me aparece que puede instalar angular.js
```

El modelo propuso cambiar de AdonisJS + PostgreSQL a **Laravel + MySQL 8.0**, mantener React compilado en local (sin Node.js en el servidor) y procesar la extracción con una cola en base de datos ejecutada por el cron de cPanel.

**Prompt 5** — Elegir la versión de Laravel:

```
en laravel me pone la siguiente versión 11.57.2, 10.50.2, funciona?
```

```
php si viene poder seleccionar la verisón 8.3
```

El modelo comprobó en la política de soporte oficial de Laravel que las versiones 10 y 11 que ofrece el instalador de cPanel ya no reciben parches de seguridad. Recomendó crear el proyecto en local con Composer en lugar de usar ese instalador, y elegir **Laravel 13** con PHP 8.3, que tiene soporte de seguridad hasta 2028.

---

## 2. Arquitectura del sistema

**Prompt 1** — Incluido en el Prompt 3 anterior. El modelo mantuvo el monolito AdonisJS 7 + React 19 y cambió la pieza de IA: de embeddings con pgvector a extracción con un modelo de visión (Claude). Justificó usar visión en lugar de OCR clásico por la variedad de formatos y la letra manuscrita.

**Prompt 2** — Incluido en el Prompt 4 anterior. La arquitectura final es un monolito Laravel en cPanel que sirve la SPA React y la API JSON desde el mismo dominio, con autenticación Sanctum por cookie y una cola de trabajos procesada por cron, para no chocar con el límite de tiempo de PHP en hosting compartido. La búsqueda tolerante a acentos se resuelve con el cotejamiento `utf8mb4_0900_ai_ci` de MySQL y un índice FULLTEXT, en lugar de `pg_trgm`.

---

## 3. Modelo de datos

**Prompt 1** — Incluido en el mismo encargo. Entidades User, Patient, Prescription y PrescribedMedication, con estados `processing`, `draft`, `confirmed` y `failed`, la respuesta original de la IA en `raw_extraction` y el cálculo de tratamientos activos a partir de `start_date` y `duration_days`.

---

## 4. Especificación de la API

**Prompt 1** — Incluido en el mismo encargo. Tres endpoints en OpenAPI 3: subir una receta, confirmar un borrador y consultar el historial con filtros.

---

## 5. Historias de usuario

**Prompt 1** — Incluido en el mismo encargo. Cinco historias must-have con criterios Dado/Cuando/Entonces, siguiendo la Lección 2 (de 3 a 5 funcionalidades must-have, en lenguaje de negocio).

---

## 6. Tickets de trabajo

**Prompt 1** — Incluido en el mismo encargo. Tres tickets detallados (base de datos, backend de extracción y frontend de historial) y el backlog restante.

---

## 7. Pull requests

*Se documentarán en las Entregas 2 y 3.*

---

## Ajustes humanos y criterio

**1. Cambié la idea del proyecto por una necesidad real.**
La IA me propuso tres ideas y al principio elegí MatchCV (búsqueda semántica de candidatos). Después la cambié por MiReceta porque resuelve un problema que vivo: mi hijo es asmático y lo llevo seguido al pediatra. Cuando llego a consulta no encuentro las recetas anteriores para comparar o recordar qué medicamentos le han dado, en qué dosis y desde cuándo. Prefiero construir algo que voy a usar que una idea que solo se vea bien técnicamente.

**2. Mantuve los perfiles de familiares porque son mi caso principal.**
La IA agregó los perfiles de familiares por su cuenta. Los mantuve y los dejé como must-have porque el expediente que más necesito no es el mío, sino el de mi hijo.

**3. Ajusté el stack a mi infraestructura.**
La primera propuesta era Node.js (AdonisJS) + PostgreSQL, desplegado en Vercel, Render y Supabase. Para la entrega final necesito dar una URL funcionando, y ya tengo un hosting con cPanel, PHP y MySQL pero sin Node.js. Pedí cambiar a Laravel + MySQL y mantener React compilado en local. Acepté perder la búsqueda tolerante a errores de escritura que daba PostgreSQL (`pg_trgm`) a cambio de desplegar en un servidor que ya tengo y controlo.

**4. Descarté las versiones de Laravel que ofrecía mi hosting.**
El instalador de cPanel solo ofrecía Laravel 10 y 11. Antes de usarlos pregunté si funcionaban, y la política de soporte oficial confirma que ya no reciben parches de seguridad. Como la app guarda datos de salud, cambié mi hosting a PHP 8.3 y elegí Laravel 13, que tiene soporte hasta 2028.

**5. Confirmación humana obligatoria.**
Mantuve como regla que nada de lo que lea la IA se guarde sin que yo lo revise. Las recetas de pediatría suelen ser manuscritas, y un error en una dosis o un medicamento mal leído no es aceptable en un historial de salud.
