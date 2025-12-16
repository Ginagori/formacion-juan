# Setup del IDE: Configurando Tu Laboratorio de IA

**Tiempo estimado:** 45-60 minutos (instalación incluida)

---

## ¿Por Qué Necesitas un IDE?

Hasta ahora has usado ChatGPT o Claude en el navegador. Eso está bien para conversaciones, pero para **crear proyectos reales** necesitas algo más potente.

Un **IDE** (Entorno de Desarrollo Integrado) es como:
- El navegador web es a navegar internet
- Lo que Microsoft Word es a escribir documentos
- **Lo que el IDE es a crear software y proyectos de IA**

Con un IDE + IA puedes:
- Crear aplicaciones web
- Construir automatizaciones
- Desarrollar agentes de IA
- Tener la IA como tu "copiloto" mientras trabajas

---

## Lo Que Vamos a Instalar

```
1. VS Code          → El IDE (gratis, el más popular)
2. Claude Code      → La IA integrada en VS Code
3. Git              → Control de versiones (guardar tu trabajo)
4. Node.js          → Para proyectos web (opcional por ahora)
```

---

## Paso 1: Instalar VS Code

### Windows

1. Ve a [code.visualstudio.com](https://code.visualstudio.com)
2. Haz clic en el botón grande "Download for Windows"
3. Ejecuta el instalador descargado
4. Opciones recomendadas durante instalación:
   - ✅ Agregar "Abrir con Code" al menú contextual
   - ✅ Agregar a PATH
   - ✅ Registrar Code como editor predeterminado
5. Haz clic en "Instalar"

### Mac

1. Ve a [code.visualstudio.com](https://code.visualstudio.com)
2. Descarga la versión para Mac
3. Abre el archivo .zip descargado
4. Arrastra "Visual Studio Code" a tu carpeta de Aplicaciones

### Verificar Instalación

1. Abre VS Code
2. Deberías ver una pantalla de bienvenida
3. ¡Listo! Tienes tu IDE instalado

---

## Paso 2: Conociendo VS Code (5 minutos)

Antes de continuar, familiarízate con las partes principales:

```
┌─────────────────────────────────────────────────────────┐
│  [Archivo] [Editar] [Ver] ...            ← Menú        │
├─────────────────────────────────────────────────────────┤
│ │📁│ │                                      │          │
│ │🔍│ │     Área Principal                   │          │
│ │🔀│ │     (aquí editas código)             │          │
│ │🧩│ │                                      │          │
│ │▶️│ │                                      │          │
│     │                                      │          │
├─────────────────────────────────────────────────────────┤
│  Terminal / Problemas / Output              ← Panel    │
└─────────────────────────────────────────────────────────┘

Barra lateral izquierda:
📁 Explorer    - Ver archivos de tu proyecto
🔍 Buscar      - Buscar en todos los archivos
🔀 Git         - Control de versiones
🧩 Extensiones - Instalar complementos
▶️ Ejecutar    - Correr tu código
```

### Atajos Esenciales

| Atajo (Windows) | Atajo (Mac) | Acción |
|-----------------|-------------|--------|
| Ctrl + S | Cmd + S | Guardar archivo |
| Ctrl + P | Cmd + P | Buscar archivo |
| Ctrl + Shift + P | Cmd + Shift + P | Menú de comandos |
| Ctrl + ` | Cmd + ` | Abrir/cerrar terminal |
| Ctrl + B | Cmd + B | Mostrar/ocultar barra lateral |

---

## Paso 3: Instalar Git

Git es el sistema que usan todos los programadores para:
- Guardar versiones de su trabajo
- Colaborar con otros
- No perder cambios importantes

### Windows

1. Ve a [git-scm.com](https://git-scm.com)
2. Descarga Git para Windows
3. Ejecuta el instalador
4. Usa las opciones predeterminadas (Next, Next, Next...)
5. En "Choosing the default editor", selecciona "Visual Studio Code"

### Mac

1. Abre la Terminal (Aplicaciones → Utilidades → Terminal)
2. Escribe: `git --version`
3. Si no está instalado, te pedirá instalarlo automáticamente
4. Acepta la instalación

### Verificar Instalación

1. Abre VS Code
2. Presiona Ctrl + ` (o Cmd + `) para abrir la terminal
3. Escribe: `git --version`
4. Deberías ver algo como: `git version 2.43.0`

---

## Paso 4: Instalar Claude Code

Claude Code es la extensión que integra la IA Claude directamente en VS Code.

### Instalación

1. En VS Code, haz clic en el ícono de Extensiones (🧩) en la barra lateral
2. En el buscador, escribe: `Claude`
3. Busca "Claude" (por Anthropic)
4. Haz clic en "Install"
5. Espera a que se instale

### Configuración Inicial

1. Después de instalar, verás un ícono de Claude en la barra lateral
2. Haz clic en él
3. Te pedirá iniciar sesión con tu cuenta de Anthropic
4. Si no tienes cuenta:
   - Ve a [claude.ai](https://claude.ai)
   - Crea una cuenta (gratis para empezar)
5. Autoriza la conexión

### Verificar que Funciona

1. Abre el panel de Claude (clic en el ícono)
2. Escribe: "Hola, ¿puedes verme?"
3. Claude debería responder
4. ¡Listo! Tienes IA integrada en tu IDE

---

## Paso 5: Tu Primera Interacción en el IDE

Vamos a hacer algo simple para verificar que todo funciona.

### Crear una Carpeta de Proyecto

1. Crea una carpeta en tu computadora llamada `mis-proyectos-ia`
   - Windows: En el Explorador de Archivos, clic derecho → Nueva carpeta
   - Mac: En Finder, clic derecho → Nueva carpeta

2. En VS Code: Archivo → Abrir Carpeta → Selecciona `mis-proyectos-ia`

### Crear Tu Primer Archivo

1. En el panel izquierdo (Explorer), haz clic derecho
2. Selecciona "Nuevo Archivo"
3. Nómbralo: `mi-contexto.md`
4. Escribe en él tu documento de contexto del ejercicio anterior

### Pedirle Algo a Claude

1. Abre el panel de Claude
2. Escribe:

```
Mira el archivo mi-contexto.md que acabo de crear.
Basándote en esa información, sugiere 3 formas en que
podría usar IA para mejorar mi negocio.
```

3. Claude leerá tu archivo y te dará sugerencias personalizadas

**¡Esto es el poder de tener la IA integrada en tu entorno de trabajo!**

---

## Paso 6: Entendiendo la Estructura de Proyectos

Cuando trabajes en proyectos, verás estructuras como esta:

```
mi-proyecto/
├── .claude/           ← Configuración de Claude
│   └── commands/      ← Comandos personalizados (slash commands)
├── CLAUDE.md          ← Reglas del proyecto para la IA
├── README.md          ← Descripción del proyecto
├── src/               ← Código fuente
│   ├── main.py
│   └── utils.py
└── docs/              ← Documentación
    └── guia.md
```

Por ahora solo necesitas entender:
- **CLAUDE.md** = Las "reglas del juego" para la IA
- **README.md** = Qué es el proyecto y cómo usarlo
- Todo está organizado en carpetas lógicas

---

## Extensiones Recomendadas

Instala estas extensiones para mejorar tu experiencia:

### Esenciales

| Extensión | Para qué sirve |
|-----------|----------------|
| Spanish Language Pack | VS Code en español |
| Prettier | Formatea tu código automáticamente |
| GitLens | Ver historial de cambios |

### Para Desarrollo Web (cuando llegues ahí)

| Extensión | Para qué sirve |
|-----------|----------------|
| Live Server | Ver tu web en tiempo real |
| ES7+ React/Redux | Ayuda con código JavaScript |
| Python | Si usarás Python |

### Cómo Instalar Extensiones

1. Clic en el ícono de Extensiones (🧩)
2. Buscar el nombre
3. Clic en "Install"

---

## Solución de Problemas Comunes

### "Claude no responde"

1. Verifica tu conexión a internet
2. Revisa que estés logueado (clic en el ícono de Claude)
3. Reinicia VS Code

### "Git no se reconoce"

1. Cierra y abre VS Code
2. Si persiste, reinicia tu computadora
3. Verifica la instalación: abre terminal y escribe `git --version`

### "No veo la terminal"

1. Menú: Ver → Terminal
2. O presiona Ctrl + ` (la tecla junto al 1)

### "No encuentro mis archivos"

1. Asegúrate de abrir la carpeta correcta: Archivo → Abrir Carpeta
2. Los archivos aparecen en el panel izquierdo (Explorer)

---

## Ejercicio: Tu Primer Proyecto

Vamos a crear una estructura básica para que practiques:

### 1. Crea esta estructura de carpetas:

```
mi-primer-proyecto/
├── CLAUDE.md
├── README.md
└── docs/
    └── ideas.md
```

**Cómo hacerlo:**
1. Crea carpeta `mi-primer-proyecto`
2. Ábrela en VS Code
3. Crea los archivos (clic derecho → Nuevo Archivo)
4. Para la carpeta `docs`, clic derecho → Nueva Carpeta

### 2. Llena el contenido:

**README.md:**
```markdown
# Mi Primer Proyecto

Este es mi primer proyecto usando VS Code y Claude.

## Objetivo
Aprender a usar IA para desarrollo.

## Estado
En progreso - aprendiendo los fundamentos.
```

**CLAUDE.md:**
```markdown
# Reglas del Proyecto

## Quién Soy
Soy [tu nombre], dueño de [tu negocio].
Estoy aprendiendo a crear proyectos con IA.

## Estilo de Comunicación
- Usa español
- Sé claro y directo
- Explica las cosas como si fuera principiante

## Lo Que Estoy Construyendo
Por ahora solo estoy practicando.
```

**docs/ideas.md:**
```markdown
# Ideas para Mi Negocio

## Automatizaciones que me gustaría crear:
1.
2.
3.

## Problemas que quiero resolver con IA:
1.
2.
3.
```

### 3. Prueba con Claude:

```
Lee todos los archivos de este proyecto.
Dame un resumen de lo que entiendes y sugiere
cuál debería ser mi siguiente paso de aprendizaje.
```

---

## Lo Que Acabas de Lograr

✅ Instalaste VS Code (tu nuevo laboratorio)
✅ Instalaste Git (para guardar tu trabajo)
✅ Configuraste Claude Code (IA integrada)
✅ Creaste tu primer proyecto
✅ Interactuaste con la IA en el IDE

**Ya no eres solo un usuario de ChatGPT. Ahora tienes las herramientas para CREAR.**

---

## Siguiente Paso

Con tu entorno listo, es hora de construir algo real. En el siguiente capítulo crearás tu primer proyecto práctico.

**[06-tu-primer-proyecto.md](06-tu-primer-proyecto.md)** - Manos a la Obra

---

## Checklist de Verificación

Antes de continuar, asegúrate:

- [ ] VS Code instalado y abre correctamente
- [ ] Puedo abrir la terminal en VS Code (Ctrl + `)
- [ ] Git instalado (`git --version` funciona)
- [ ] Claude Code instalado y puedo conversar con él
- [ ] Creé mi carpeta de proyectos
- [ ] Completé el ejercicio del primer proyecto

**Si algo no funciona, no avances. Resuelve primero los problemas.**
