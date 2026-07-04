# Documentación Técnica - PetCare

## 1. Arquitectura del Sistema

A continuación se presenta el diagrama de la arquitectura del sistema implementado:

```mermaid
graph TD
    %% Nodos
    Client[Cliente / Navegador Web]
    Google[Google OAuth]
    
    subgraph Frontend [Frontend - Next.js 15]
        UI[Componentes UI]
        Context[AuthContext]
        Middleware[Next.js Middleware]
        Axios[Cliente Axios]
    end
    
    subgraph Render [Despliegue - Render]
        subgraph Backend [Backend - Express.js API]
            Routes[Rutas API]
            Controllers[Controladores]
            Middlewares[Express Middlewares]
            Services[Servicios / Utils]
            ORM[Prisma ORM]
        end
    end
    
    subgraph Supabase [Supabase Cloud]
        DB[(PostgreSQL)]
        Storage[Supabase Storage - Imágenes]
    end

    %% Relaciones
    Client <-->|HTTP/REST| UI
    Client -->|Autenticación| Google
    UI <--> Context
    UI --> Middleware
    Context <--> Axios
    Axios <-->|Peticiones HTTP/REST| Routes
    
    Routes --> Middlewares
    Middlewares --> Controllers
    Controllers --> Services
    Controllers <--> ORM
    
    Services -->|Sube/Actualiza| Storage
    ORM <-->|TCP/IP| DB
    Google -->|Verifica Token| Controllers
```

### Flujo Completo de una Petición
1. **Interacción del Usuario:** El usuario realiza una acción en el navegador (ej. agendar un servicio).
2. **Frontend (Next.js):** El componente de React captura la acción. Si es una ruta protegida, el `middleware.ts` de Next.js verifica la existencia de un token JWT en las cookies.
3. **Petición HTTP:** Se utiliza una instancia configurada de `Axios` que inyecta automáticamente el token JWT en las cabeceras (Interceptor) y se envía la petición al backend.
4. **Backend (Express):**
   - **Rutas y Middlewares:** La petición llega a una ruta específica (ej. `/api/reservations`). El middleware de autenticación (`auth.middleware.ts`) valida el JWT. Otros middlewares (`validate.middleware.ts`) usan `Zod` para validar el payload de la petición.
   - **Controlador:** El controlador procesa la lógica de negocio (ej. verifica si la mascota pertenece al usuario, si la fecha es válida, etc.).
   - **Prisma ORM:** El controlador se comunica con Prisma para ejecutar la consulta (inserción de la reserva) hacia la base de datos.
5. **Base de Datos (Supabase):** PostgreSQL almacena la información. Si la petición incluye una foto, el utilitario de Supabase Storage se encarga de subirla a un bucket.
6. **Respuesta:** La base de datos responde al backend, este formatea un JSON y lo devuelve al frontend. El frontend actualiza el estado de la UI (usando hooks) y le muestra un mensaje de éxito al usuario.

---

## 2. Tecnologías Utilizadas

| Tecnología | Categoría | Uso dentro del proyecto | Justificación |
| :--- | :--- | :--- | :--- |
| **Next.js 15** | Frontend | Framework principal para la interfaz de usuario, enrutamiento y SSR/CSR. | Ofrece un excelente rendimiento, App Router para estructura y Server Components nativos. |
| **React 18** | Frontend | Librería base para la construcción de interfaces. | Facilita la creación de componentes interactivos y manejo de estados. |
| **TailwindCSS** | Estilos | Framework de utilidades CSS para diseño. | Permite un desarrollo rápido, diseño responsivo y fácil personalización sin salir del HTML/JSX. |
| **Axios** | Librerías | Cliente HTTP para consumir la API. | Implementado para manejar interceptores globales para inyección de tokens JWT y manejo de errores (401). |
| **Express.js** | Backend | Framework de servidor en Node.js. | Ligero y robusto para construir las API RESTful. |
| **Prisma** | ORM | Interfaz de comunicación con la base de datos. | Tipado estricto con TypeScript, migraciones fáciles y consultas legibles. |
| **PostgreSQL (Supabase)** | Base de Datos | Almacenamiento persistente de datos relacionales. | Motor potente, robusto y alojado en la nube para fácil acceso. |
| **Supabase Storage** | Almacenamiento | Bucket para alojar fotos de mascotas. | Alternativa moderna para guardar blobs e imágenes sin sobrecargar el servidor backend. |
| **JWT (JSON Web Token)** | Autenticación | Manejo de sesiones sin estado (stateless). | Permite mantener sesiones seguras mediante tokens intercambiados en cabeceras HTTP. |
| **Google OAuth** | Autenticación | Inicio de sesión con cuenta de Google. | Mejora la experiencia de usuario facilitando un registro/login rápido (implementado con `google-auth-library` y `@react-oauth/google`). |
| **Zod** | Librerías | Validación de esquemas en Frontend y Backend. | Garantiza que los datos recibidos (ej. formularios) cumplan con los tipos esperados antes de procesarlos. |
| **Render** | Despliegue | Hosting para el backend (API Express). | Plataforma PaaS sencilla para desplegar aplicaciones Node.js (configurado en `render.yaml`). |

---

## 3. Conceptos de Next.js Aplicados

| Concepto | ¿Se utiliza? | Archivo(s) | Explicación |
| :--- | :--- | :--- | :--- |
| **App Router** | Sí | `src/app/*` | El proyecto usa el nuevo paradigma de Next.js ubicado en la carpeta `app`, abandonando el antiguo `pages`. |
| **Sistema de Enrutamiento** | Sí | `src/app/(dashboard)/dashboard/page.tsx`, etc. | Rutas definidas basándose en carpetas y archivos `page.tsx`. |
| **Layouts** | Sí | `src/app/layout.tsx`, `src/app/(dashboard)/layout.tsx` | Permite envolver múltiples páginas en componentes comunes (ej. el Header global o el Sidebar del dashboard) para preservar estado entre navegaciones. |
| **Route Groups** | Sí | `(auth)`, `(dashboard)` | Permite organizar rutas lógicamente sin que la carpeta afecte la URL (ej. `/login` no es `/auth/login`). |
| **RSC (Server Components)** | Sí | `src/app/page.tsx`, `src/app/(dashboard)/pets/[id]/page.tsx` | Páginas por defecto en App Router. Reducen el JavaScript enviado al cliente y permiten acceso directo a cookies o variables de entorno en el servidor. |
| **Client Components** | Sí | `src/app/services/page.tsx`, `src/components/ui/*` | Se utiliza la directiva `'use client'` para páginas o componentes que requieren interactividad (hooks como `useState`, `useEffect` o eventos `onClick`). |
| **Data Fetching** | Sí | `src/app/(dashboard)/pets/[id]/page.tsx`, y Axios en Frontend | Se utiliza fetch nativo de Next.js en RSC y Axios en Client Components para la obtención de datos de la API Express. |
| **Middleware** | Sí | `src/middleware.ts` | Intercepta las solicitudes antes de completarse para redirigir rutas protegidas según la existencia de la cookie `petcare_token` o verificar permisos de admin. |
| **API Routes** | No | N/A | El proyecto delega toda la lógica de backend a un servidor **Express** independiente en lugar de usar las Route Handlers de Next.js (`app/api/route.ts`). |
| **CSS Modules** | No | N/A | Todo el estilado está basado en TailwindCSS (`globals.css`) y componentes utilitarios en lugar de CSS Modules tradicionales. |

---

## 4. Renderizado de Next.js

Estrategias de renderizado implementadas a nivel de página:

| Ruta | Renderizado | Justificación |
| :--- | :--- | :--- |
| `/` (Landing Page) | **SSR** (Server-Side Rendering) | Es un Server Component que utiliza la función `cookies()` de `next/headers` para leer el estado de sesión dinámicamente en cada petición y decidir qué botones mostrar. |
| `/services` | **CSR** (Client-Side Rendering) | Declara `'use client'`. Realiza la carga de servicios asíncronamente mediante un `useEffect` usando Axios en el navegador. Muestra un estado de "loading" mientras tanto. |
| `/(dashboard)/dashboard` | **CSR** | Declara `'use client'`. Emplea hooks (`useAuth`, `useEffect`) para fetchear reservas y mascotas específicas del usuario autenticado luego del montaje en el cliente. |
| `/(dashboard)/pets/[id]` | **SSR** | Es un Server Component. Obtiene el token de las `cookies()` en el servidor, realiza el fetch con `cache: 'no-store'` (evita SSG/ISR) y renderiza el HTML con la data de la mascota antes de enviarlo al cliente. Útil para SEO y metadatos dinámicos. |
| `/(dashboard)/pets/[id]/edit`| **CSR** | Páginas con formularios pesados (creación/edición) suelen usar CSR con librerías como react-hook-form y manejan el guardado en el cliente. |

> *(Nota: SSG puro e ISR no se utilizan explícitamente ya que las consultas a la base de datos dependen en gran medida del contexto del usuario autenticado, priorizando SSR o CSR).*

---

## 5. Flujo Cliente - Servidor

### Flujo de Autenticación (Google OAuth)
1. **Cliente:** El usuario hace clic en "Continuar con Google". El widget de `@react-oauth/google` se comunica con Google y devuelve un `credential` token.
2. **Frontend:** El AuthContext llama a `loginWithGoogle` enviando el `credential` vía HTTP POST con Axios hacia `/api/auth/google`.
3. **Servidor (Express):** El controlador de auth utiliza `google-auth-library` para verificar el token recibido contra el Client ID seguro. Extrae el `email` y `name`.
4. **Base de Datos (Prisma):** Se hace un `upsert` (buscar o crear). Si el usuario no existe se crea; si existe se actualiza su foto.
5. **Generación JWT:** Se firma un token JWT propio del sistema PetCare y se envía en la respuesta (junto a los datos del usuario).
6. **Frontend:** El `AuthContext` guarda el token y el usuario en estado y cookies. Luego redirige al dashboard.

### Flujo de Creación de Reserva
1. **Cliente:** El usuario (en CSR) llena un formulario seleccionando la Mascota, Servicio, Fecha y Hora.
2. **Frontend:** Se llama a `api.post('/api/reservations', formData)`. El interceptor de Axios añade el header `Authorization: Bearer <token>`.
3. **Servidor (Express):** 
   - El `auth.middleware` verifica y decodifica el token. Inyecta `req.user`.
   - Se procesa la ruta en el controlador `createReservation`.
   - El controlador verifica (con Prisma) si la mascota pertenece realmente al usuario (`pet.ownerId === req.user.id`). Verifica si el servicio está activo y que la fecha no esté en el pasado.
4. **Base de Datos:** Se inserta el registro `Reservation` mediante Prisma.
5. **Respuesta:** El servidor retorna código HTTP 201 y un JSON de éxito.
6. **Frontend:** Redirige a la vista de Reservas y muestra un mensaje confirmatorio.

---

## 6. Buenas Prácticas Implementadas

* **Arquitectura por capas:** Separación clara en Backend (`routes`, `controllers`, `middlewares`, `schemas`, `utils`).
* **Componentes reutilizables:** Existencia de una carpeta `components/ui` en el Frontend conteniendo `Button`, `Input`, `Badge` y `Modal` para evitar duplicación.
* **Variables de entorno:** Archivos `.env` ignorados por git y uso de `.env.example` en Frontend y Backend para mantener credenciales seguras.
* **JWT:** Utilizado activamente (`utils/jwt.ts` en backend) y en el ciclo de vida del Frontend (`auth.ts`, `Axios Interceptor`).
* **Google OAuth:** Configurado e implementado de forma segura verificando el token provisto por Google en el backend.
* **Roles:** Uso del enum de Prisma (`ADMIN`, `CLIENTE`). Middlewares como `requireRole` o `requireAdminOrOwner` protegen las rutas en Express, y el `middleware.ts` en Next.js defiende rutas como `/dashboard/admin`.
* **Middlewares:**
  - *Express:* `authenticate`, `requireRole`, `validate` (Zod), `uploadPetPhoto` (Multer), `ErrorHandler` global en `index.ts`.
  - *Next.js:* Control de acceso entre `/login` y rutas protegidas como `/dashboard`.
* **Validaciones:** Se utiliza **Zod** a nivel de backend (`src/schemas/*`) mediante un middleware que valida el `req.body` antes de llegar a los controladores.
* **Prisma ORM:** Abstracción segura e inteligente de tipos para PostgreSQL. Archivo `schema.prisma` organizado y referenciado correctamente, incluso con borrado en cascada (`onDelete: Cascade`).
* **Manejo de errores:** Captura centralizada de errores en el backend (Express error handler) que evita respuestas rotas. En Frontend, Axios Interceptor detecta `401` globalmente para desloguear.
* **Separación Frontend/Backend:** Repositorios o carpetas totalmente desacopladas. Se comunican estrictamente mediante APIs REST JSON.
* **TypeScript:** Fuertemente tipado en ambos lados, incluyendo Interfaces como `ApiResponse`, `Pet`, `Reservation` que aseguran consistencia.
* **Responsive Design:** Clases utilitarias en Tailwind para asegurar la adaptabilidad móvil (`md:`, `lg:`, `flex-col sm:flex-row`).
* **Subida de imágenes:** Implementación de `Multer` en memoria que pasa los buffers a un servicio externo de alojamiento moderno (`Supabase Storage`), extrayendo blobs de la base de datos principal (`utils/supabaseStorage.ts`).
* **Modularización:** Uso de Context API (`AuthContext.tsx`) y utilidades centralizadas (`lib/axios.ts`).
