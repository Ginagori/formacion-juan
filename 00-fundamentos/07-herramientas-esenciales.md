# Herramientas Esenciales: Git, GitHub, Supabase y Más

**Tiempo estimado:** 40-50 minutos

---

## Por Qué Necesitas Estas Herramientas

Cuando creas proyectos con IA, necesitas:

| Necesidad | Herramienta | Por qué |
|-----------|-------------|---------|
| Guardar tu trabajo | **Git** | No perder cambios, volver atrás si algo falla |
| Compartir/respaldar código | **GitHub** | Tu código en la nube, colaboración |
| Base de datos | **Supabase** | Guardar datos de usuarios, productos, etc. |
| Autenticación | **Supabase Auth** | Login de usuarios sin programar desde cero |
| Hosting | **Vercel/Netlify** | Publicar tu app en internet |

---

## Git: Tu Máquina del Tiempo

### ¿Qué es Git?

Git es un sistema que guarda "fotos" de tu proyecto en diferentes momentos.

```
Sin Git:
proyecto_v1.zip
proyecto_v2_final.zip
proyecto_v2_final_FINAL.zip
proyecto_v2_final_FINAL_ahora_si.zip  ← Caos

Con Git:
proyecto/
  └── .git/  ← Git guarda todo el historial aquí
              Puedes volver a cualquier momento
```

### Conceptos Básicos

#### Repositorio (Repo)
Una carpeta de proyecto con Git activado.

#### Commit
Una "foto" de tu proyecto en un momento específico.
```
Commit 1: "Crear estructura inicial"
Commit 2: "Agregar página de inicio"
Commit 3: "Agregar formulario de contacto"
```

#### Branch (Rama)
Una línea paralela de desarrollo.
```
main ────●────●────●────●  (versión estable)
              │
              └────●────●  feature/nueva-pagina (experimento)
```

### Comandos Esenciales

No necesitas memorizarlos - Claude te ayudará. Pero es bueno conocerlos:

```bash
# Iniciar Git en una carpeta
git init

# Ver estado actual
git status

# Preparar archivos para guardar
git add .

# Guardar una "foto" (commit)
git commit -m "Descripción de los cambios"

# Ver historial
git log

# Subir a GitHub
git push

# Descargar cambios
git pull
```

### En VS Code (Más Fácil)

1. Abre el panel de Git (ícono de ramificación en la barra lateral)
2. Verás los archivos modificados
3. Haz clic en "+" para preparar cambios
4. Escribe un mensaje y haz clic en "✓ Commit"

---

## GitHub: Tu Código en la Nube

### ¿Qué es GitHub?

GitHub es como Google Drive, pero para código:
- Respaldo en la nube
- Puedes compartir con otros
- Historial de todos los cambios
- Muchas herramientas adicionales

### Crear una Cuenta

1. Ve a [github.com](https://github.com)
2. Haz clic en "Sign up"
3. Usa tu email
4. Elige un nombre de usuario (será público)
5. Verifica tu email

### Tu Primer Repositorio

#### Opción A: Desde GitHub (Más Fácil)

1. En GitHub, clic en "+" → "New repository"
2. Nombre: `mi-primer-proyecto`
3. Descripción: "Mi primer proyecto con IA"
4. ✅ "Add a README file"
5. Clic en "Create repository"
6. Clic en "Code" → Copia la URL
7. En VS Code: Terminal → `git clone [URL]`

#### Opción B: Subir Proyecto Existente

```bash
# En la terminal de VS Code, dentro de tu proyecto:
git init
git add .
git commit -m "Primer commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

### Estructura Típica de un Repo

```
mi-proyecto/
├── .git/              ← Carpeta oculta de Git (no tocar)
├── .gitignore         ← Archivos que Git debe ignorar
├── README.md          ← Descripción del proyecto
├── CLAUDE.md          ← Reglas para la IA
└── src/               ← Tu código
```

### El Archivo .gitignore

Archivos que NO quieres subir a GitHub:

```gitignore
# Secretos (MUY IMPORTANTE)
.env
.env.local
*.key

# Dependencias (se reinstalan)
node_modules/
__pycache__/

# Archivos del sistema
.DS_Store
Thumbs.db

# Archivos de IDEs
.vscode/
.idea/
```

**NUNCA subas archivos con contraseñas o claves API a GitHub.**

---

## Supabase: Tu Backend Sin Complicaciones

### ¿Qué es Supabase?

Supabase es una plataforma que te da:
- **Base de datos** (PostgreSQL) - Guardar información
- **Autenticación** - Login de usuarios
- **Storage** - Guardar archivos/imágenes
- **APIs automáticas** - Acceso a tus datos

Todo sin programar el backend desde cero.

### Por Qué Supabase

| Alternativa | Problema | Supabase |
|-------------|----------|----------|
| Programar todo | Meses de trabajo | Minutos |
| Firebase | Propiedad de Google, costoso | Open source, más barato |
| Hacer tu servidor | Necesitas saber mucho | Todo listo |

### Crear una Cuenta

1. Ve a [supabase.com](https://supabase.com)
2. Clic en "Start your project"
3. Inicia sesión con GitHub (más fácil)
4. Crea una organización (puede ser tu nombre)

### Tu Primer Proyecto en Supabase

1. Clic en "New project"
2. Nombre: `mi-app`
3. Contraseña de base de datos: **Guárdala bien**
4. Región: La más cercana a ti
5. Clic en "Create new project"
6. Espera 2-3 minutos

### Crear una Tabla (Base de Datos)

Ejemplo: Una tabla de clientes para tu negocio.

1. Ve a "Table Editor" en el menú lateral
2. Clic en "Create a new table"
3. Nombre: `clientes`
4. Agrega columnas:

| Nombre | Tipo | Notas |
|--------|------|-------|
| id | uuid | Primary key (automático) |
| created_at | timestamp | Cuándo se creó (automático) |
| nombre | text | Nombre del cliente |
| telefono | text | Teléfono |
| email | text | Email |
| notas | text | Notas adicionales |

5. Clic en "Save"

### Obtener Tus Claves

Para conectar tu app con Supabase:

1. Ve a "Settings" → "API"
2. Copia:
   - **Project URL**: `https://xxxx.supabase.co`
   - **anon public key**: `eyJhbGc...` (esta es pública, OK compartir)
   - **service_role key**: `eyJhbGc...` (esta es SECRETA, nunca compartir)

### Guardar Claves de Forma Segura

Crea un archivo `.env` en tu proyecto:

```env
# Supabase
SUPABASE_URL=https://xxxx.supabase.co
SUPABASE_ANON_KEY=eyJhbGc...tu_clave_anon...
SUPABASE_SERVICE_KEY=eyJhbGc...tu_clave_secreta...
```

**IMPORTANTE:** Agrega `.env` a tu `.gitignore` para no subirlo a GitHub.

### Autenticación con Supabase

Supabase tiene login listo para usar:

1. Ve a "Authentication" → "Providers"
2. Activa los que quieras:
   - Email/Password (básico)
   - Google
   - GitHub
   - etc.

Tu app puede tener login profesional en minutos, no semanas.

---

## Vercel/Netlify: Publicar Tu App

### ¿Qué Son?

Servicios que publican tu app en internet automáticamente.

| Servicio | Mejor para | Precio |
|----------|------------|--------|
| **Vercel** | Apps React/Next.js | Gratis para empezar |
| **Netlify** | Sitios web, apps simples | Gratis para empezar |

### Publicar con Vercel

1. Ve a [vercel.com](https://vercel.com)
2. Inicia sesión con GitHub
3. Clic en "Add New" → "Project"
4. Selecciona tu repositorio de GitHub
5. Clic en "Deploy"
6. En 1-2 minutos, tu app está en internet

**Cada vez que hagas `git push`, Vercel actualiza tu app automáticamente.**

### Publicar con Netlify

1. Ve a [netlify.com](https://netlify.com)
2. Inicia sesión con GitHub
3. Clic en "Add new site" → "Import an existing project"
4. Conecta tu repositorio
5. Clic en "Deploy site"

---

## Variables de Entorno (.env)

### ¿Qué Son?

Configuraciones secretas que tu app necesita pero no deben estar en el código.

```
❌ Mal (en el código):
const password = "mi_password_123"

✅ Bien (en .env):
const password = process.env.DATABASE_PASSWORD
```

### Archivo .env

```env
# Base de datos
DATABASE_URL=postgresql://user:pass@host:5432/db

# Supabase
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_KEY=eyJhbG...

# APIs externas
OPENAI_API_KEY=sk-...
STRIPE_SECRET_KEY=sk_live_...

# Configuración
NODE_ENV=development
```

### Regla de Oro

```gitignore
# En .gitignore - SIEMPRE
.env
.env.local
.env.production
```

**Nunca, NUNCA subas archivos .env a GitHub.**

### Variables en Vercel/Netlify

Cuando publicas, necesitas configurar las variables ahí:

1. Ve a tu proyecto en Vercel/Netlify
2. Settings → Environment Variables
3. Agrega cada variable manualmente
4. Redeploy

---

## APIs: Conectar Servicios

### ¿Qué es una API?

Una forma de que tu app hable con otros servicios.

```
Tu App  →  API de Supabase  →  Base de datos
Tu App  →  API de OpenAI    →  Respuestas de IA
Tu App  →  API de Stripe    →  Pagos
```

### API Keys (Claves de API)

Son como contraseñas para usar APIs:

```
OpenAI:  sk-abc123...
Stripe:  sk_live_xyz...
Claude:  sk-ant-...
```

**Estas claves son secretas.** Si alguien las obtiene, puede usar el servicio con tu cuenta (y cobrarte).

### Dónde Guardar API Keys

```
✅ En archivo .env (local)
✅ En variables de entorno de Vercel/Netlify
✅ En un gestor de secretos

❌ En el código directamente
❌ En GitHub
❌ Compartidas por email/chat
```

---

## Flujo de Trabajo Completo

Así se ve un proyecto típico:

```
1. CREAR PROYECTO
   └── Crear repo en GitHub
   └── Clonar a tu computadora
   └── Crear proyecto en Supabase
   └── Configurar .env con claves

2. DESARROLLAR
   └── Escribir código (con ayuda de Claude)
   └── Probar localmente
   └── git add, commit, push

3. PUBLICAR
   └── Conectar GitHub con Vercel
   └── Configurar variables de entorno
   └── Deploy automático

4. ITERAR
   └── Hacer cambios
   └── git push
   └── Vercel actualiza automáticamente
```

---

## Ejercicio Práctico

### Configura Tu Entorno Completo

1. **GitHub**
   - [ ] Crear cuenta en github.com
   - [ ] Crear tu primer repositorio
   - [ ] Clonarlo a tu computadora

2. **Supabase**
   - [ ] Crear cuenta en supabase.com
   - [ ] Crear un proyecto
   - [ ] Crear una tabla de prueba (ej: `clientes`)
   - [ ] Copiar tus claves

3. **Variables de Entorno**
   - [ ] Crear archivo `.env` en tu proyecto
   - [ ] Agregar claves de Supabase
   - [ ] Verificar que `.env` está en `.gitignore`

4. **Primer Push**
   - [ ] `git add .`
   - [ ] `git commit -m "Configuración inicial"`
   - [ ] `git push`
   - [ ] Verificar en GitHub que `.env` NO se subió

---

## Recursos Adicionales

### Tutoriales Recomendados

- **Git:** [learngitbranching.js.org](https://learngitbranching.js.org) (interactivo)
- **GitHub:** Documentación oficial de GitHub
- **Supabase:** [supabase.com/docs](https://supabase.com/docs)

### Cuando Tengas Dudas

Pregúntale a Claude:
```
"Explícame cómo hacer [X] en Git/GitHub/Supabase.
Soy principiante, dame los pasos simples."
```

---

## Siguiente Paso

Hay una pieza más del ecosistema de Claude que debes conocer: los MCP Servers y Skills que extienden sus capacidades.

**Siguiente: [08-mcp-y-skills.md](08-mcp-y-skills.md)** - Superpoderes para Claude

Después estarás listo para el playbook completo:
- [../01-discovery/](../01-discovery/) - Empieza a planificar tu primer proyecto real

---

## Glosario Rápido

| Término | Significado |
|---------|-------------|
| **Repo** | Repositorio - carpeta de proyecto con Git |
| **Commit** | Guardar una versión de tu código |
| **Push** | Subir cambios a GitHub |
| **Pull** | Descargar cambios de GitHub |
| **Clone** | Copiar un repo de GitHub a tu computadora |
| **Branch** | Rama - línea paralela de desarrollo |
| **Merge** | Unir dos ramas |
| **.env** | Archivo de variables secretas |
| **API Key** | Clave para usar un servicio externo |
| **Deploy** | Publicar tu app en internet |
