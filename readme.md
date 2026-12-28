## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**

Miguel Arturo Castro Campos

### **0.2. Nombre del proyecto:**

**MiReceta**: expediente personal de recetas médicas.

### **0.3. Descripción breve del proyecto:**

MiReceta es una aplicación web para que una persona digitalice y conserve las recetas médicas que recibe, suyas o de un familiar a su cargo. El usuario toma una foto o sube el PDF de la receta y la IA extrae los datos: médico, fecha, diagnóstico y, por cada medicamento, la dosis, la frecuencia y la duración. El usuario revisa y confirma la información antes de guardarla. Después puede consultar su historial por medicamento, por rango de fechas o por médico, y ver qué tratamientos tiene activos hoy.

### **0.4. URL del proyecto:**

Pendiente (se publicará en la Entrega 3). Se desplegará en un hosting propio con cPanel, bajo un dominio o subdominio con HTTPS.

### 0.5. URL o archivo comprimido del repositorio

`https://github.com/MiguelCastroUnilogic/AI4Devs-finalproject`

---

## 1. Descripción general del producto

### **1.1. Objetivo:**

**Problema.** Las recetas médicas en papel se pierden, se borran o se quedan en un cajón. Cuando un médico nuevo pregunta "¿qué medicamentos ha tomado?" o "¿desde cuándo toma esto?", el paciente rara vez puede responder con precisión. El problema se agrava cuando alguien lleva el control de los tratamientos de un familiar, por ejemplo un padre o una madre mayores con varios especialistas.

**Solución.** MiReceta convierte cada receta en un registro digital estructurado y consultable. La IA hace la captura pesada, el usuario la confirma, y el historial completo queda disponible en segundos.

**Para quién.** Pacientes con tratamientos frecuentes o crónicos y personas que cuidan a un familiar. Es una herramienta de **uso personal**: no está dirigida a médicos ni a clínicas.

**Valor.**
- Historial de medicamentos completo y ordenado, listo para mostrarse en cualquier consulta.
- Saber de inmediato qué tratamientos están activos y cuándo terminan.
- Capturar una receta toma menos de un minuto: foto y confirmación.

**Lo que MiReceta *no* hace:** no diagnostica, no recomienda medicamentos ni dosis y no sustituye la indicación del médico. Solo registra lo que el médico recetó. La app lo indica de forma visible.

### **1.2. Características y funcionalidades principales:**

MVP (must-have):

1. **Perfiles de paciente:** el usuario lleva su propio expediente y puede agregar familiares a su cargo (nombre, fecha de nacimiento, alergias conocidas). Cada receta pertenece a un perfil.
2. **Digitalización de recetas con IA:** el usuario sube una foto o un PDF de la receta. Un modelo de visión extrae en JSON estructurado el médico, la especialidad, la fecha, el diagnóstico y la lista de medicamentos con su principio activo, presentación, dosis, frecuencia, vía, duración e indicaciones.
3. **Revisión y confirmación:** los datos extraídos se muestran en un formulario editable junto a la imagen original. Nada se guarda como definitivo hasta que el usuario lo confirma, y los campos que la IA marcó con poca confianza se resaltan.
4. **Consulta del historial:** búsqueda por nombre comercial o principio activo, sin importar mayúsculas ni acentos (por ejemplo, "losartan" encuentra "Losartán" y también la receta donde aparece como "Cozaar"). Filtro por rango de fechas y por médico o especialidad. Cada resultado enlaza con la receta original.
5. **Tratamientos activos:** vista de los medicamentos vigentes hoy, calculados a partir de la fecha de inicio y la duración, con los días restantes de cada uno.

Fuera del MVP (posibles mejoras):
- Recordatorios de toma por correo (con el cron de cPanel).
- Preguntas en lenguaje natural sobre el historial ("¿qué me recetaron para la presión el año pasado?").
- Exportar el historial a PDF para llevarlo a una consulta.
- Compartir temporalmente un perfil con otro familiar.

### **1.3. Diseño y experiencia de usuario:**

Flujo principal:

1. El usuario inicia sesión y elige un **perfil** (el suyo o el de un familiar).
2. En el **inicio del perfil** ve los tratamientos activos y las últimas recetas.
3. Pulsa **"Agregar receta"** y toma una foto o sube un archivo. La receta queda en estado *procesando*.
4. En segundos se abre la pantalla de **revisión**: a la izquierda la imagen, a la derecha el formulario con los datos extraídos. El usuario corrige lo necesario y **confirma**.
5. En **Historial** busca por medicamento, filtra por fechas o por médico, y abre cualquier receta para ver la imagen original.

Diseño responsive pensado primero para móvil, porque la foto de la receta se toma con el teléfono.

*Las capturas y el video del flujo se añadirán en la Entrega 3.*

### **1.4. Instrucciones de instalación:**

> Se completarán y verificarán en la Entrega 2, cuando exista el código. Previsto:

**Requisitos en local:** PHP 8.3+, Composer, MySQL 8.0+, Node.js 20+ (solo para compilar el frontend) y una clave de API de Anthropic.

```bash
# 1. Dependencias
composer install
npm install

# 2. Configuración
cp .env.example .env        # rellenar DB_*, ANTHROPIC_API_KEY
php artisan key:generate

# 3. Base de datos (crear antes una BD vacía "mireceta" en MySQL)
php artisan migrate --seed  # usuario de prueba con un perfil y recetas ficticias

# 4. Ejecutar en desarrollo (tres terminales)
php artisan serve           # http://localhost:8000
npm run dev                 # Vite con recarga en caliente
php artisan queue:work      # procesa la extracción de recetas
```

**Despliegue en cPanel (producción):**

```bash
# En local: compilar el frontend y dependencias de producción
npm run build               # genera public/build/
composer install --no-dev --optimize-autoloader
```

1. En **MultiPHP Manager**, seleccionar PHP 8.3 para el dominio. Laravel 13 requiere PHP 8.3 o superior.
2. Subir el proyecto a `~/mireceta/` (fuera de `public_html`) con Git de cPanel o por FTP, incluyendo `vendor/` y `public/build/`.
3. Apuntar la raíz del dominio o subdominio a `~/mireceta/public`.
4. Crear la BD y su usuario en **MySQL® Databases**, y configurar `.env` en el servidor (`APP_ENV=production`, `APP_DEBUG=false`).
5. Ejecutar `php artisan migrate --force` y `php artisan storage:link` desde la **Terminal** de cPanel. Si el hosting no tiene terminal, importar el SQL de las migraciones en phpMyAdmin.
6. Crear en **Cron Jobs** la tarea `* * * * * php ~/mireceta/artisan schedule:run`, que procesa la cola de recetas.
7. Activar HTTPS con **SSL/TLS Status → AutoSSL**.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

```mermaid
flowchart LR
    U[Usuario<br/>móvil o navegador] -->|HTTPS| APP

    subgraph CP[Hosting cPanel]
        APP[Laravel 13<br/>sirve la SPA React<br/>+ API JSON /api]
        Q[Cola en BD<br/>procesada por cron]
        DB[(MySQL 8.0)]
        ST[(storage/app/private<br/>imágenes y PDF)]
        APP --> DB
        APP --> ST
        APP --> Q
        Q --> DB
    end

    Q -->|imagen de la receta| LLM[API de Anthropic<br/>Claude con visión]
    LLM -->|JSON estructurado| Q
```

**Patrón:** monolito por capas en Laravel (ruta → controlador → servicio → modelo). El frontend es una SPA en React que Laravel sirve desde el mismo dominio y que consume la API JSON en `/api`.

**Por qué esta arquitectura:**
- **Se ajusta a la infraestructura disponible:** un hosting con cPanel, PHP 8.3 y MySQL 8.0 que ya se tiene contratado. No hace falta Node.js en el servidor, porque React se compila en local y se sube como archivos estáticos.
- **Laravel:** framework maduro con autenticación, ORM (Eloquent), validación, colas, cifrado y almacenamiento ya resueltos. Funciona muy bien en hosting compartido.
- **Un solo dominio para la SPA y la API:** la autenticación por cookie de sesión (Laravel Sanctum) funciona sin configurar CORS ni guardar tokens en el navegador.
- **Extracción con un modelo de visión** en lugar de OCR clásico (Tesseract) seguido de reglas: las recetas mexicanas varían mucho de formato, muchas están escritas a mano y mezclan sellos y membretes. Un modelo multimodal devuelve directamente la estructura que necesitamos y además indica qué campos son dudosos.
- **Cola en base de datos procesada por cron:** la extracción tarda unos segundos. Hacerla fuera de la petición evita el límite de tiempo de PHP en hosting compartido, y no requiere Redis ni procesos permanentes.

**Contras asumidos:**
- En hosting compartido no hay procesos siempre activos: la cola se revisa cada minuto con el cron, así que una receta puede tardar hasta un minuto en pasar a revisión. La interfaz lo comunica con el estado *procesando*.
- El despliegue es más manual que en plataformas como Vercel (Git de cPanel o FTP).
- La extracción depende de un proveedor externo: coste por receta y envío de datos de salud a un tercero. Se mitiga enviando solo la imagen, sin datos del usuario, avisando y pidiendo consentimiento explícito, y guardando el resultado para no reprocesar.
- La IA puede equivocarse con letra manuscrita. Por eso la confirmación humana es obligatoria y forma parte del diseño.

### **2.2. Descripción de componentes principales:**

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Frontend | React 19 + TypeScript, compilado con Vite; shadcn/ui, TanStack Query, React Router | Perfiles, captura de recetas, revisión, historial y tratamientos activos. |
| Backend API | Laravel 13 (PHP 8.3), Eloquent ORM, Form Requests (validación) | Lógica de negocio, validación y orquestación de la IA. |
| Autenticación | Laravel Sanctum (modo SPA, cookie de sesión) | Registro, inicio de sesión y protección de la API. |
| Autorización | Policies de Laravel | Acceso solo a perfiles propios. |
| Servicio de extracción | API de Anthropic (Claude, entrada de imagen) vía cliente HTTP de Laravel | Convierte la imagen o el PDF de la receta en JSON con campos y nivel de confianza. |
| Cola de trabajos | Laravel Queue (driver `database`) + cron de cPanel | Procesa la extracción fuera de la petición web. |
| Servicio de tratamientos | Lógica propia | Calcula fechas de fin y tratamientos vigentes. |
| Base de datos | MySQL 8.0, cotejamiento `utf8mb4_0900_ai_ci` | Datos relacionales y búsqueda sin distinguir acentos ni mayúsculas. |
| Almacenamiento | Disco `local` de Laravel (`storage/app/private`), fuera de la carpeta pública | Guarda los archivos originales de las recetas. |
| Tests | Pest (backend), Vitest + Testing Library (frontend), Playwright (E2E) | Pirámide de tests. |

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

```
/
├── app/
│   ├── Http/
│   │   ├── Controllers/Api/    # Auth, Patients, Prescriptions, Medications
│   │   └── Requests/           # validación de entrada (Form Requests)
│   ├── Models/                 # User, Patient, Prescription, PrescribedMedication
│   ├── Policies/               # PatientPolicy, PrescriptionPolicy
│   ├── Services/               # PrescriptionExtractor, TreatmentService, MedicationSearch
│   ├── Jobs/                   # ExtractPrescriptionJob
│   └── Http/Resources/         # forma pública de cada modelo en la API
├── database/
│   ├── migrations/
│   └── seeders/                # datos ficticios, nunca recetas reales
├── resources/
│   ├── js/                     # SPA React + TypeScript
│   │   ├── components/         # ui/ (shadcn) + componentes propios
│   │   ├── pages/              # Login, Profiles, ProfileHome, NewPrescription, Review, History
│   │   ├── api/                # cliente HTTP y hooks de TanStack Query
│   │   └── types/
│   └── views/app.blade.php     # punto de entrada que carga la SPA
├── routes/
│   ├── api.php                 # API JSON
│   ├── web.php                 # devuelve la SPA
│   └── console.php             # tareas programadas (cola)
├── tests/                      # Feature/ y Unit/ (Pest)
├── e2e/                        # Playwright
├── docs/                       # diagramas y especificaciones (SDD)
├── CLAUDE.md                   # convenciones para el agente de código
├── README.md
└── prompts.md
```

La estructura sigue las convenciones de Laravel y añade tres piezas: `Services/`, que aísla la llamada al modelo de IA para poder simularla en los tests; `Jobs/`, que saca la extracción de la petición web; y `Policies/`, que centraliza la regla más importante del sistema: nadie accede a perfiles que no son suyos.

### **2.4. Infraestructura y despliegue**

```mermaid
flowchart LR
    DEV[Equipo local<br/>npm run build<br/>composer install --no-dev] --> GH[GitHub<br/>rama main]
    GH -->|push| CI[GitHub Actions<br/>lint + tests]
    GH -->|Git de cPanel o FTP| CP[Hosting cPanel<br/>PHP 8.3 + MySQL 8.0]
    CP --> CRON[Cron cada minuto<br/>schedule:run → cola]
```

- **Servidor:** hosting compartido con cPanel, PHP 8.3 y MySQL 8.0.
- **Frontend:** se compila en local o en CI (`npm run build`) y los archivos de `public/build/` se suben junto con la app. No se necesita Node.js en el servidor.
- **Código:** se despliega con **Git™ Version Control** de cPanel (con un archivo `.cpanel.yml` que copia los archivos a su destino) o, como alternativa, por FTP.
- **Raíz web:** el dominio o subdominio apunta a `~/mireceta/public`. El resto del proyecto (código, `.env`, archivos de recetas) queda fuera del alcance web.
- **Cola:** un cron de cPanel ejecuta `php artisan schedule:run` cada minuto. Esa tarea lanza `queue:work --stop-when-empty` para procesar las recetas pendientes.
- **HTTPS:** certificado gratuito con AutoSSL de cPanel.
- **CI:** GitHub Actions ejecuta los linters y los tests (Pest, Vitest) en cada push y PR.
- **Secretos:** `.env` solo en el servidor. El repo contiene `.env.example`.
- **Datos de la demo:** solo recetas ficticias creadas para el proyecto, nunca recetas reales de personas.

### **2.5. Seguridad**

Los datos de salud son **datos personales sensibles** (en México los regula la Ley Federal de Protección de Datos Personales en Posesión de los Particulares), así que la seguridad es un requisito central del MVP:

- **Autenticación:** Laravel Sanctum en modo SPA, con cookie de sesión `httpOnly`, `secure` y `sameSite=lax` y protección CSRF. Contraseñas con hash bcrypt o argon2.
- **Autorización por perfil:** cada consulta comprueba con una *Policy* que el perfil pertenece al usuario. Si no, responde 404 para no revelar que el recurso existe. Hay tests específicos para esto.
- **Cifrado:** HTTPS en tránsito (AutoSSL). Los campos más sensibles (diagnóstico e indicaciones) se guardan cifrados con el *cast* `encrypted` de Laravel, que usa la `APP_KEY`.
- **Archivos privados:** las recetas se guardan en `storage/app/private`, fuera de la carpeta pública. Solo se sirven a través de un endpoint que comprueba la sesión y la propiedad del perfil.
- **Consentimiento y aviso de privacidad:** antes de la primera digitalización se informa que la imagen se procesa con un proveedor externo de IA, y se pide aceptación explícita.
- **Minimización hacia la IA:** al modelo solo se envía la imagen de la receta, sin nombre de usuario, correo ni otros datos del perfil.
- **Derecho de supresión:** borrar una receta o un perfil elimina también los archivos y los medicamentos asociados.
- **Validación de entrada:** Form Requests en todos los endpoints. Los archivos se limitan a JPG, PNG y PDF de hasta 10 MB, y se comprueba el tipo real del archivo (regla `mimes` / `mimetypes`).
- **Inyección de prompts:** el contenido de la imagen se trata como dato. La salida del modelo se valida contra un esquema antes de mostrarse y nunca se ejecuta.
- **Configuración de producción:** `APP_DEBUG=false`, `.env` fuera de la raíz web y sin secretos ni datos reales en el repositorio.
- **Límite de peticiones** (*rate limiting* de Laravel) en login y en subida de recetas.

### **2.6. Tests**

Pirámide de tests prevista (se implementará en las Entregas 2 y 3):

- **Unitarios (Pest / Vitest):**
  - `TreatmentService`: un medicamento de 7 días que empieza el 1 de marzo termina el 7 de marzo. Los tratamientos sin duración ("uso continuo") siempre aparecen como activos.
  - `PrescriptionExtractor`: una respuesta del modelo con campos faltantes o con un formato inválido se rechaza o se marca para revisión.
  - `MedicationSearch`: "losartan" encuentra "Losartán" y la búsqueda por principio activo devuelve el nombre comercial.
  - Frontend: el formulario de revisión resalta los campos de baja confianza y no permite confirmar si falta el nombre de un medicamento.
- **Integración / Feature (Pest + BD MySQL de test, con la API de IA simulada con `Http::fake()`):**
  - `POST /api/patients/{id}/prescriptions` guarda el archivo, encola el trabajo y, al procesarlo, deja la receta en estado `draft` con los datos extraídos.
  - `POST /api/prescriptions/{id}/confirm` guarda los medicamentos confirmados y cambia el estado a `confirmed`.
  - `GET /api/patients/{id}/medications` filtra correctamente por texto, fechas, médico y `active=true`.
  - Un usuario no puede leer ni modificar recetas del perfil de otro usuario (404).
- **E2E (Playwright):** iniciar sesión → elegir perfil → subir una receta de ejemplo → corregir un campo → confirmar → buscar el medicamento en el historial → verlo en tratamientos activos.

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

Todas las tablas usan el motor InnoDB y el cotejamiento `utf8mb4_0900_ai_ci`, que no distingue acentos ni mayúsculas.

```mermaid
erDiagram
    USERS ||--o{ PATIENTS : "administra"
    PATIENTS ||--o{ PRESCRIPTIONS : "tiene"
    PRESCRIPTIONS ||--o{ PRESCRIBED_MEDICATIONS : "incluye"

    USERS {
        bigint id PK
        varchar name "NOT NULL"
        varchar email UK "NOT NULL"
        varchar password "NOT NULL, hash"
        timestamp ai_consent_at "consentimiento de procesamiento con IA"
        timestamp created_at
        timestamp updated_at
    }

    PATIENTS {
        bigint id PK
        bigint user_id FK "NOT NULL"
        varchar full_name "NOT NULL"
        date birth_date
        enum relationship "NOT NULL: self, parent, child, partner, other"
        text known_allergies
        timestamp created_at
        timestamp updated_at
    }

    PRESCRIPTIONS {
        bigint id PK
        bigint patient_id FK "NOT NULL"
        date issued_on "fecha de la receta"
        varchar doctor_name
        varchar doctor_license "cédula profesional"
        varchar specialty
        varchar institution "clínica u hospital"
        text diagnosis "cifrado"
        varchar file_path "NOT NULL"
        varchar file_mime "NOT NULL"
        enum status "NOT NULL: processing, draft, confirmed, failed"
        json raw_extraction "respuesta original de la IA"
        varchar processing_error
        timestamp confirmed_at
        timestamp created_at
        timestamp updated_at
    }

    PRESCRIBED_MEDICATIONS {
        bigint id PK
        bigint prescription_id FK "NOT NULL"
        varchar brand_name "nombre comercial"
        varchar active_ingredient "principio activo"
        varchar presentation "ej. tabletas 50 mg"
        varchar dose "ej. 1 tableta"
        varchar frequency "ej. cada 12 horas"
        enum route "oral, topica, inyectable, otra"
        smallint duration_days "NULL = uso continuo"
        date start_date "NOT NULL"
        date end_date "calculada"
        text instructions "cifrado"
        timestamp created_at
        timestamp updated_at
    }
```

Laravel crea además sus tablas internas: `sessions`, `jobs`, `failed_jobs`, `cache` y `password_reset_tokens`.

### **3.2. Descripción de entidades principales:**

**USERS**: la persona que tiene la cuenta.
- `id` (PK), `name`, `email` (único, obligatorio), `password` (hash).
- `ai_consent_at`: fecha en que aceptó el procesamiento con IA. Si es nula, no se permite digitalizar.
- Relación: 1 usuario → N perfiles de paciente.

**PATIENTS**: un expediente. Puede ser el propio usuario o un familiar a su cargo.
- `id` (PK), `user_id` (FK → USERS, obligatorio, `ON DELETE CASCADE`).
- `full_name` (obligatorio), `birth_date`, `known_allergies` (opcionales).
- `relationship`: `self`, `parent`, `child`, `partner` u `other`. Cada usuario tiene como máximo un perfil `self` (se valida en la aplicación, porque MySQL no tiene índices únicos parciales).
- Relación: 1 perfil → N recetas.

**PRESCRIPTIONS**: una receta médica digitalizada.
- `id` (PK), `patient_id` (FK → PATIENTS, obligatorio, `ON DELETE CASCADE`).
- `issued_on`, `doctor_name`, `doctor_license`, `specialty`, `institution`: datos de la receta. Pueden ser nulos mientras está en borrador.
- `diagnosis`: cifrado con el *cast* `encrypted` de Laravel (por eso es `TEXT`).
- `file_path` y `file_mime`: ruta y tipo del archivo original en `storage/app/private`.
- `status`: `processing` (en cola o extrayendo), `draft` (extraída y pendiente de revisión), `confirmed` (revisada por el usuario) o `failed` (con `processing_error`).
- `raw_extraction` (JSON): la respuesta original del modelo, incluida la confianza por campo. Se conserva para auditar y comparar con lo que corrigió el usuario.
- **Regla:** solo las recetas `confirmed` aparecen en el historial y en los tratamientos activos.
- Índices: `(patient_id, issued_on)` y `(patient_id, specialty)`.

**PRESCRIBED_MEDICATIONS**: cada medicamento recetado dentro de una receta.
- `id` (PK), `prescription_id` (FK → PRESCRIPTIONS, obligatorio, `ON DELETE CASCADE`).
- `brand_name` y `active_ingredient`: al menos uno de los dos es obligatorio al confirmar.
- `presentation`, `dose`, `frequency`, `route`, `instructions`: tal como vienen en la receta, en texto libre. Se guardan sin interpretar, porque la app no hace recomendaciones médicas.
- `duration_days`: duración en días. `NULL` significa uso continuo o sin fecha de fin.
- `start_date`: por defecto, la fecha de la receta. `end_date` = `start_date + duration_days - 1` (nula si el uso es continuo).
- Un medicamento está **activo** si `start_date <= hoy` y (`end_date` es nula o `end_date >= hoy`).
- Índices: `FULLTEXT (brand_name, active_ingredient)` para la búsqueda por palabras, índices normales sobre cada columna para búsquedas por prefijo (`LIKE 'losar%'`), e índice `(end_date)` para los tratamientos activos.

---

## 4. Especificación de la API

Los tres endpoints principales, en formato OpenAPI 3. Todos requieren sesión iniciada (cookie de Sanctum) y que el perfil pertenezca al usuario.

```yaml
openapi: 3.0.3
info:
  title: MiReceta API
  version: 0.1.0
paths:
  /api/patients/{patientId}/prescriptions:
    post:
      summary: Subir la foto o el PDF de una receta y encolar la extracción con IA
      parameters:
        - { name: patientId, in: path, required: true, schema: { type: integer } }
      requestBody:
        required: true
        content:
          multipart/form-data:
            schema:
              type: object
              required: [file]
              properties:
                file: { type: string, format: binary, description: 'JPG, PNG o PDF, máx. 10 MB' }
      responses:
        '202':
          description: Receta recibida; queda en estado processing y pasa a draft al terminar la extracción
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Prescription' }
        '403': { description: El usuario no ha dado su consentimiento para el procesamiento con IA }
        '404': { description: El perfil no existe o no pertenece al usuario }
        '422': { description: Archivo no válido (tipo o tamaño) }

  /api/prescriptions/{prescriptionId}/confirm:
    post:
      summary: Confirmar (con correcciones) los datos de una receta en borrador
      parameters:
        - { name: prescriptionId, in: path, required: true, schema: { type: integer } }
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [issuedOn, medications]
              properties:
                issuedOn: { type: string, format: date }
                doctorName: { type: string, maxLength: 150 }
                doctorLicense: { type: string, maxLength: 20 }
                specialty: { type: string, maxLength: 100 }
                institution: { type: string, maxLength: 150 }
                diagnosis: { type: string, maxLength: 1000 }
                medications:
                  type: array
                  minItems: 1
                  items: { $ref: '#/components/schemas/MedicationInput' }
      responses:
        '200':
          description: Receta confirmada
          content:
            application/json:
              schema: { $ref: '#/components/schemas/Prescription' }
        '404': { description: La receta no existe o no pertenece al usuario }
        '409': { description: La receta no está en estado draft }
        '422': { description: Error de validación }

  /api/patients/{patientId}/medications:
    get:
      summary: Consultar el historial de medicamentos de un perfil
      parameters:
        - { name: patientId, in: path, required: true, schema: { type: integer } }
        - name: q
          in: query
          description: Nombre comercial o principio activo (sin distinguir acentos ni mayúsculas)
          schema: { type: string }
        - { name: from, in: query, schema: { type: string, format: date } }
        - { name: to, in: query, schema: { type: string, format: date } }
        - { name: doctor, in: query, schema: { type: string } }
        - { name: specialty, in: query, schema: { type: string } }
        - name: active
          in: query
          description: Si es true, solo los tratamientos vigentes hoy
          schema: { type: boolean }
        - { name: page, in: query, schema: { type: integer, default: 1 } }
      responses:
        '200':
          description: Medicamentos de recetas confirmadas, del más reciente al más antiguo
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items: { $ref: '#/components/schemas/MedicationHistoryItem' }
                  meta:
                    type: object
                    properties:
                      total: { type: integer }
                      current_page: { type: integer }
        '404': { description: El perfil no existe o no pertenece al usuario }

components:
  schemas:
    MedicationInput:
      type: object
      properties:
        brandName: { type: string, maxLength: 120 }
        activeIngredient: { type: string, maxLength: 120 }
        presentation: { type: string, maxLength: 120 }
        dose: { type: string, maxLength: 120 }
        frequency: { type: string, maxLength: 120 }
        route: { type: string, enum: [oral, topica, inyectable, otra] }
        durationDays: { type: integer, minimum: 1, nullable: true }
        startDate: { type: string, format: date }
        instructions: { type: string, maxLength: 1000 }
    Prescription:
      type: object
      properties:
        id: { type: integer }
        status: { type: string, enum: [processing, draft, confirmed, failed] }
        issuedOn: { type: string, format: date, nullable: true }
        doctorName: { type: string, nullable: true }
        specialty: { type: string, nullable: true }
        fileUrl: { type: string, description: 'Endpoint protegido que entrega el archivo original' }
        extraction:
          type: object
          nullable: true
          description: Datos propuestos por la IA, con confianza por campo (solo en draft)
        medications:
          type: array
          items: { $ref: '#/components/schemas/MedicationInput' }
    MedicationHistoryItem:
      type: object
      properties:
        id: { type: integer }
        brandName: { type: string, nullable: true }
        activeIngredient: { type: string, nullable: true }
        dose: { type: string }
        frequency: { type: string }
        startDate: { type: string, format: date }
        endDate: { type: string, format: date, nullable: true }
        isActive: { type: boolean }
        daysRemaining: { type: integer, nullable: true }
        prescription:
          type: object
          properties:
            id: { type: integer }
            issuedOn: { type: string, format: date }
            doctorName: { type: string }
            specialty: { type: string }
```

**Ejemplo:** `GET /api/patients/3/medications?q=losartan&from=2026-01-01`

```json
{
  "data": [
    {
      "id": 41,
      "brandName": "Cozaar",
      "activeIngredient": "Losartán potásico",
      "dose": "1 tableta de 50 mg",
      "frequency": "cada 24 horas",
      "startDate": "2026-10-02",
      "endDate": null,
      "isActive": true,
      "daysRemaining": null,
      "prescription": { "id": 17, "issuedOn": "2026-10-02", "doctorName": "Dra. Laura Méndez", "specialty": "Cardiología" }
    }
  ],
  "meta": { "total": 1, "current_page": 1 }
}
```

*Todos los datos de los ejemplos son ficticios.*

---

## 5. Historias de Usuario

**Historia de Usuario 1: Digitalizar una receta**

> **Como** paciente, **quiero** tomarle una foto a mi receta y que la app capture sus datos, **para** no tener que transcribirla a mano ni conservar el papel.

Criterios de aceptación:
- **Dado** que estoy en un perfil y ya acepté el aviso de procesamiento con IA, **cuando** subo una foto o un PDF de una receta, **entonces** la receta aparece con estado *procesando*.
- **Dado** que la extracción termina (en menos de dos minutos), **entonces** veo la imagen junto a un formulario con médico, fecha, diagnóstico y cada medicamento con su dosis, frecuencia y duración.
- **Dado** que la imagen no es legible o no es una receta, **entonces** veo un mensaje claro y puedo capturar los datos a mano o subir otra foto.
- **Dado** que no he aceptado el aviso de privacidad, **cuando** intento digitalizar, **entonces** se me muestra el aviso y no se envía nada a la IA hasta que lo acepte.

Prioridad: Must-have · Estimación: 8 puntos

**Historia de Usuario 2: Revisar y confirmar los datos extraídos**

> **Como** paciente, **quiero** revisar y corregir lo que la IA leyó antes de guardarlo, **para** estar seguro de que mi historial es correcto.

Criterios de aceptación:
- **Dado** que una receta está en borrador, **entonces** los campos que la IA marcó con baja confianza aparecen resaltados.
- **Dado** que edito, agrego o elimino un medicamento, **cuando** confirmo, **entonces** se guarda exactamente lo que yo dejé en el formulario.
- **Dado** que un medicamento no tiene ni nombre comercial ni principio activo, **cuando** intento confirmar, **entonces** veo un error en ese medicamento y la receta no se confirma.
- **Dado** que una receta sigue en borrador, **entonces** no aparece en el historial ni en los tratamientos activos.

Prioridad: Must-have · Estimación: 5 puntos

**Historia de Usuario 3: Consultar el historial de medicamentos**

> **Como** paciente, **quiero** buscar en mis recetas por medicamento, fecha o médico, **para** responder con precisión cuando un médico me pregunta qué he tomado.

Criterios de aceptación:
- **Dado** que escribo el nombre de un medicamento o el inicio del nombre, sin acentos o en minúsculas ("losartan", "losar"), **entonces** veo todas las veces que me lo recetaron, buscando tanto por nombre comercial como por principio activo.
- **Dado** que elijo un rango de fechas, **entonces** solo veo medicamentos de recetas emitidas en ese rango.
- **Dado** que filtro por médico o especialidad, **entonces** solo veo medicamentos recetados por ese médico o especialidad.
- **Dado** que abro un resultado, **entonces** veo la receta completa y la imagen original.

Prioridad: Must-have · Estimación: 5 puntos

**Historia de Usuario 4: Ver mis tratamientos activos**

> **Como** paciente, **quiero** ver qué medicamentos debo estar tomando hoy y cuántos días me quedan, **para** no olvidar ninguno ni seguir uno que ya terminó.

Criterios de aceptación:
- **Dado** que tengo recetas confirmadas, **cuando** abro el inicio del perfil, **entonces** veo los medicamentos vigentes hoy con su dosis, frecuencia y días restantes.
- **Dado** que un medicamento es de uso continuo, **entonces** aparece como activo con la etiqueta "uso continuo".
- **Dado** que un tratamiento terminó ayer, **entonces** ya no aparece en activos, pero sí en el historial.

Prioridad: Must-have · Estimación: 3 puntos

**Historia de Usuario 5: Administrar perfiles de familiares**

> **Como** persona que cuida a un familiar, **quiero** llevar un expediente separado para cada uno, **para** no mezclar sus recetas con las mías.

Criterios de aceptación:
- **Dado** que estoy en "Perfiles", **cuando** agrego un familiar con su nombre y parentesco, **entonces** aparece como un perfil nuevo vacío.
- **Dado** que cambio de perfil, **entonces** el historial y los tratamientos activos que veo son solo los de ese perfil.
- **Dado** que elimino un perfil y confirmo, **entonces** se eliminan sus recetas y archivos.

Prioridad: Must-have · Estimación: 3 puntos

---

## 6. Tickets de Trabajo

Cada historia se divide en tickets técnicos. Estos son tres representativos (base de datos, backend y frontend). El resto se lista al final.

**Ticket 1 — [BD] Esquema inicial de perfiles, recetas y medicamentos en MySQL** · Historias 1 a 5

- **Descripción:** crear las migraciones de Laravel para `patients`, `prescriptions` y `prescribed_medications` (además de `users`, `sessions` y `jobs`, que Laravel ya trae), según el modelo de datos.
- **Tareas:**
  1. Configurar `config/database.php` con `charset = utf8mb4` y `collation = utf8mb4_0900_ai_ci`.
  2. Migraciones de las tres tablas con sus FK (`constrained()->cascadeOnDelete()`) y valores por defecto de `status` y `relationship`.
  3. Columnas `diagnosis` e `instructions` como `TEXT`, para guardar el valor cifrado.
  4. Índices: `FULLTEXT (brand_name, active_ingredient)`, índices simples sobre `brand_name` y `active_ingredient`, e índices `(patient_id, issued_on)` y `(end_date)`.
  5. Modelos Eloquent con relaciones y *casts* (`encrypted`, `date`, `array` para `raw_extraction`).
  6. Seeder con un usuario de prueba, dos perfiles y recetas **ficticias**.
- **Criterios de aceptación:** `php artisan migrate:fresh --seed` funciona sobre MySQL 8.0. `WHERE active_ingredient LIKE 'losartan%'` encuentra "Losartán potásico" gracias al cotejamiento. Las consultas de historial usan los índices (verificado con `EXPLAIN`).
- **Prioridad:** Alta · **Estimación:** 3 puntos · **Dependencias:** ninguna.

**Ticket 2 — [Backend] Subida y extracción de recetas con IA (`POST /api/patients/{id}/prescriptions`)** · Historia 1

- **Descripción:** recibir el archivo, guardarlo en el almacenamiento privado y encolar un trabajo que extrae sus datos con un modelo de visión, dejando la receta en borrador.
- **Tareas:**
  1. Ruta en `routes/api.php` con el middleware `auth:sanctum` y autorización con `PatientPolicy` (404 si el perfil es ajeno).
  2. Comprobar `ai_consent_at` (403 si no hay consentimiento).
  3. `StorePrescriptionRequest`: `required|file|mimetypes:image/jpeg,image/png,application/pdf|max:10240`.
  4. Guardar el archivo en `storage/app/private/prescriptions/{patient_id}/` con nombre aleatorio y crear la receta con `status = processing`.
  5. Encolar `ExtractPrescriptionJob` con el driver `database`.
  6. `PrescriptionExtractor`: enviar la imagen en base64 a la API de Anthropic con el cliente `Http` de Laravel, con un prompt que pide JSON con un esquema fijo y una confianza por campo, sin datos del usuario. Tiempo de espera y reintentos configurados.
  7. Validar la respuesta con el `Validator` de Laravel. Si es válida, guardar en `raw_extraction` y pasar a `draft`. Si no, `failed` con `processing_error`.
  8. Programar en `routes/console.php` que `queue:work --stop-when-empty` se ejecute cada minuto (lo lanza el cron de cPanel).
  9. Tests Feature con Pest y `Http::fake()`: caso correcto, respuesta inválida, perfil ajeno, sin consentimiento y archivo no permitido.
- **Criterios de aceptación:** la respuesta cumple el esquema de la sección 4. Con `Http::assertSent` se comprueba que el nombre y el correo del usuario no van en la petición a la IA. Los tests pasan en CI.
- **Prioridad:** Alta · **Estimación:** 5 puntos · **Dependencias:** Ticket 1.

**Ticket 3 — [Frontend] Historial de medicamentos con búsqueda y filtros** · Historia 3

- **Descripción:** pantalla `/patients/:id/history` de la SPA React para consultar medicamentos por texto, fechas, médico y especialidad.
- **Tareas:**
  1. Hook `useMedicationHistory(patientId, filtros)` con TanStack Query, que llama a `GET /api/patients/{id}/medications` enviando la cookie de sesión. Los filtros se reflejan en la URL para poder recargar o compartir la búsqueda.
  2. Barra de búsqueda con *debounce* de 300 ms, selector de rango de fechas y desplegables de médico y especialidad (componentes de shadcn/ui).
  3. Lista de resultados: medicamento, dosis y frecuencia, fechas, médico y una insignia *activo* o *terminado*.
  4. Al pulsar un resultado se abre el detalle de la receta con la imagen original.
  5. Estados de carga, vacío ("No encontramos ese medicamento en tus recetas") y error.
  6. Diseño responsive, priorizando móvil.
  7. Tests con Vitest + Testing Library de los filtros y del estado vacío.
- **Criterios de aceptación:** buscar "losartan" muestra las recetas con losartán. Combinar texto y fechas filtra correctamente. Al recargar la página se conservan los filtros. `npm run build` genera los archivos sin errores.
- **Prioridad:** Alta · **Estimación:** 5 puntos · **Dependencias:** Ticket 5 de la tabla siguiente (endpoint de historial).

**Resto del backlog del MVP:**

| # | Ticket | Historia |
|---|---|---|
| 4 | [Backend] Autenticación con Sanctum (SPA), aviso de privacidad y consentimiento de IA | Todas |
| 5 | [Backend] `GET /api/patients/{id}/medications` con búsqueda, filtros y cálculo de activos | HU3, HU4 |
| 6 | [Backend] `POST /api/prescriptions/{id}/confirm` con validación y cálculo de `end_date` | HU2 |
| 7 | [Backend] CRUD de perfiles de paciente con *Policy* de propiedad | HU5 |
| 8 | [Backend] Endpoint protegido para servir los archivos de recetas | Seguridad |
| 9 | [Frontend] Login, aviso de privacidad y selector de perfiles | HU5 |
| 10 | [Frontend] Captura de receta (cámara o archivo) con estado de procesamiento | HU1 |
| 11 | [Frontend] Pantalla de revisión: imagen junto al formulario, campos de baja confianza resaltados | HU2 |
| 12 | [Frontend] Inicio del perfil con tratamientos activos | HU4 |
| 13 | [Infra] CI con GitHub Actions y despliegue en cPanel (Git de cPanel, `.cpanel.yml`, cron, AutoSSL) | — |
| 14 | [Tests] Flujo E2E con Playwright | Todas |

---

## 7. Pull Requests

Se documentarán en las Entregas 2 y 3, a medida que se implementen los tickets.
