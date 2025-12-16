# MCP Servers y Skills: Superpoderes para Claude

**Tiempo estimado:** 30-40 minutos

---

## ¿Qué Son los MCP Servers?

**MCP** significa **Model Context Protocol** (Protocolo de Contexto del Modelo).

En términos simples: son **plugins** que le dan a Claude nuevas habilidades.

```
Claude sin MCP:
- Puede leer archivos
- Puede escribir código
- Puede responder preguntas

Claude CON MCP:
- Todo lo anterior +
- Puede buscar en Google
- Puede acceder a tu base de datos de Supabase
- Puede leer tus notas de Notion
- Puede interactuar con GitHub
- Puede enviar mensajes a Slack
- ¡Y mucho más!
```

---

## La Analogía Simple

Piensa en Claude como un smartphone nuevo:
- De fábrica hace llamadas, mensajes, fotos
- Pero puedes instalar **apps** para que haga más cosas

**Los MCP servers son las "apps" de Claude.**

---

## MCP Servers Más Útiles

### 1. Filesystem (Ya Incluido)
Lee y escribe archivos en tu computadora.
```
✅ Ya viene con Claude Code
```

### 2. GitHub
Interactúa con repositorios, issues, pull requests.
```
Ejemplo de uso:
"Crea un issue en mi repo para el bug que encontramos"
"Lista los pull requests abiertos"
"Haz commit de estos cambios"
```

### 3. Supabase
Accede directamente a tu base de datos.
```
Ejemplo de uso:
"Muéstrame los últimos 10 clientes registrados"
"Crea una nueva tabla para productos"
"Actualiza el email del usuario con ID 123"
```

### 4. Notion
Lee y modifica tus documentos de Notion.
```
Ejemplo de uso:
"Agrega esta tarea a mi lista de pendientes en Notion"
"Lee el documento de especificaciones del proyecto"
```

### 5. Brave Search / Google
Busca información en internet.
```
Ejemplo de uso:
"Busca la documentación más reciente de React"
"¿Cuáles son las mejores prácticas para autenticación en 2025?"
```

### 6. Slack
Envía y lee mensajes de Slack.
```
Ejemplo de uso:
"Envía un resumen del progreso al canal #desarrollo"
"¿Qué mensajes hay en #soporte de hoy?"
```

### 7. PostgreSQL / MySQL
Conexión directa a bases de datos.
```
Ejemplo de uso:
"Ejecuta esta query en la base de datos de producción"
"Muéstrame el esquema de la tabla usuarios"
```

---

## Cómo Instalar un MCP Server

### Paso 1: Abrir Configuración

En VS Code con Claude Code:
1. Abre la paleta de comandos: `Ctrl + Shift + P` (Windows) o `Cmd + Shift + P` (Mac)
2. Busca: "Claude: Open Settings"
3. O ve al archivo de configuración directamente

### Paso 2: Agregar el MCP Server

Los MCP se configuran en un archivo JSON. Ejemplo con Notion:

```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-notion"],
      "env": {
        "NOTION_API_KEY": "tu_clave_de_notion_aqui"
      }
    }
  }
}
```

### Paso 3: Reiniciar Claude

Después de agregar un MCP, reinicia la extensión de Claude para que lo cargue.

---

## Ejemplo Práctico: Configurar Supabase MCP

### 1. Obtén tus credenciales de Supabase
- Ve a tu proyecto en supabase.com
- Settings → API
- Copia tu Project URL y service_role key

### 2. Configura el MCP

```json
{
  "mcpServers": {
    "supabase": {
      "command": "npx",
      "args": ["-y", "@supabase/mcp-server"],
      "env": {
        "SUPABASE_URL": "https://xxxx.supabase.co",
        "SUPABASE_SERVICE_ROLE_KEY": "eyJhbGc..."
      }
    }
  }
}
```

### 3. Úsalo

Ahora puedes decirle a Claude:
```
"Muéstrame todas las tablas en mi base de datos de Supabase"
"Crea una tabla 'productos' con columnas: id, nombre, precio, descripcion"
"Inserta 5 productos de ejemplo"
```

---

## ¿Qué Son las Skills?

Las **Skills** son como "recetas" o "modos especiales" que Claude puede activar.

Mientras que los MCP le dan **herramientas**, las Skills le dan **comportamientos especializados**.

```
MCP = Herramientas (qué puede HACER)
Skills = Comportamientos (cómo debe ACTUAR)
```

---

## Skills Comunes

### 1. Skill de Análisis de Código
```
Activa un modo donde Claude:
- Revisa código en profundidad
- Busca bugs y vulnerabilidades
- Sugiere mejoras de rendimiento
- Identifica code smells
```

### 2. Skill de Documentación
```
Activa un modo donde Claude:
- Genera documentación automática
- Crea READMEs profesionales
- Documenta APIs
- Escribe guías de usuario
```

### 3. Skill de Testing
```
Activa un modo donde Claude:
- Genera tests unitarios
- Crea tests de integración
- Identifica casos edge
- Mejora cobertura de código
```

### 4. Skill de Refactoring
```
Activa un modo donde Claude:
- Mejora estructura del código
- Aplica patrones de diseño
- Reduce duplicación
- Mejora legibilidad
```

---

## Cómo Funcionan las Skills en la Práctica

### Sin Skill Específica:
```
Tú: "Revisa este código"
Claude: [Revisión general, superficial]
```

### Con Skill de Code Review:
```
Tú: Activo skill de code review
Tú: "Revisa este código"
Claude: [Análisis profundo con categorías:
         - Seguridad
         - Rendimiento
         - Mantenibilidad
         - Mejores prácticas
         - Sugerencias específicas]
```

---

## Skills Personalizadas (Slash Commands)

Puedes crear tus propias "skills" usando **slash commands**.

### Ejemplo: Skill para Responder Clientes

Crea el archivo `.claude/commands/responder-cliente.md`:

```markdown
Eres un asistente de atención al cliente para mi negocio.

Contexto de mi negocio:
- Nombre: [Tu negocio]
- Servicios: [Tus servicios]
- Tono: Profesional pero cercano

Cuando reciba un mensaje de cliente:
1. Analiza el sentimiento (positivo/negativo/neutral)
2. Identifica la intención (pregunta/queja/solicitud)
3. Genera una respuesta apropiada
4. Sugiere acciones de seguimiento si aplica

Mensaje del cliente a responder:
$ARGUMENTS
```

### Cómo Usarlo:

```
/responder-cliente "Hola, me gustaría saber si tienen disponibilidad para esta semana"
```

Claude activará ese "modo" y responderá según las instrucciones.

---

## Arquitectura: Cómo Todo Conecta

```
┌─────────────────────────────────────────────────────────┐
│                    TÚ (Usuario)                         │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    CLAUDE CODE                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   Skills    │  │   CLAUDE.md │  │   Commands  │     │
│  │ (comportar) │  │  (reglas)   │  │  (atajos)   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    MCP SERVERS                          │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐          │
│  │ GitHub │ │Supabase│ │ Notion │ │ Slack  │  ...     │
│  └────────┘ └────────┘ └────────┘ └────────┘          │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│              SERVICIOS EXTERNOS                         │
│  Repositorios, Bases de datos, APIs, Documentos...     │
└─────────────────────────────────────────────────────────┘
```

---

## Caso de Uso Real: Tu Negocio Automatizado

Imagina este escenario para tu microempresa:

### MCP Servers Configurados:
- **Notion**: Tu CRM y base de conocimiento
- **Supabase**: Tu base de datos de clientes
- **Google Calendar**: Tu agenda (si existe MCP)

### Skills/Commands Creados:
- `/nuevo-cliente`: Registra cliente en Supabase y Notion
- `/cotizacion`: Genera cotización profesional
- `/seguimiento`: Revisa clientes sin contactar en 7 días

### Flujo de Trabajo:

```
1. Llega mensaje de cliente potencial

2. Tú: "/nuevo-cliente Juan Pérez, tel 555-1234, interesado en limpieza de oficina"

3. Claude automáticamente:
   - Crea registro en Supabase
   - Crea página en Notion con detalles
   - Te sugiere respuesta inicial

4. Tú: "/cotizacion oficina 80m2, 3 veces por semana"

5. Claude genera cotización formal con tus precios

6. Una semana después:
   Tú: "/seguimiento"

7. Claude revisa Supabase, te dice:
   "Juan Pérez no ha confirmado. ¿Envío mensaje de seguimiento?"
```

**Esto es el poder de MCP + Skills combinados.**

---

## Empezando: Tu Primer MCP

Para tu primera configuración, recomiendo:

### Opción Simple: Brave Search
Te permite buscar en internet desde Claude.

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "tu_api_key_de_brave"
      }
    }
  }
}
```

Para obtener API key de Brave:
1. Ve a [brave.com/search/api](https://brave.com/search/api/)
2. Crea cuenta gratuita
3. Genera API key

### Pruébalo:
```
"Busca las mejores prácticas para landing pages en 2025"
```

---

## Recursos para MCP

### Documentación Oficial
- [MCP en Anthropic Docs](https://docs.anthropic.com/en/docs/claude-code/mcp)

### Repositorio de MCPs Oficiales
- [github.com/anthropics/mcp-servers](https://github.com/anthropics/mcp-servers)

### MCPs Populares de la Comunidad
- Notion, Supabase, Slack, Discord
- Google Drive, Dropbox
- Jira, Linear, Asana
- Y muchos más...

---

## Seguridad con MCP

### Reglas Importantes:

1. **Nunca compartas tus API keys**
   - Guárdalas en variables de entorno
   - No las subas a GitHub

2. **Revisa permisos**
   - Algunos MCP tienen acceso amplio
   - Usa keys con permisos mínimos necesarios

3. **Ambientes separados**
   - Keys de desarrollo ≠ Keys de producción
   - Nunca uses keys de producción para pruebas

4. **Revisa qué hace el MCP**
   - Lee la documentación
   - Entiende qué acciones puede realizar

---

## Ejercicio Práctico

### Crea Tu Primer Slash Command (Skill)

1. En tu proyecto, crea la carpeta `.claude/commands/` si no existe

2. Crea el archivo `analizar-idea.md`:

```markdown
Eres un mentor de negocios experimentado.

Analiza la siguiente idea de negocio o feature:

1. **Viabilidad**: ¿Es técnicamente posible? ¿Qué tan difícil?
2. **Mercado**: ¿Hay demanda? ¿Quién pagaría por esto?
3. **Competencia**: ¿Qué alternativas existen?
4. **Recursos**: ¿Qué necesito para implementarlo?
5. **Recomendación**: ¿Vale la pena? ¿Por qué?

Sé honesto y directo. Si es mala idea, dilo claramente.

Idea a analizar:
$ARGUMENTS
```

3. Pruébalo:
```
/analizar-idea "Una app para que dueños de mascotas encuentren veterinarios cercanos con disponibilidad en tiempo real"
```

---

## Siguiente Paso

Con MCP y Skills, tienes las herramientas para crear flujos de trabajo muy poderosos. Ahora estás listo para el playbook completo:

**[../01-discovery/](../01-discovery/)** - Empieza a planificar tu primer proyecto real

---

## Resumen

| Concepto | Qué es | Para qué sirve |
|----------|--------|----------------|
| **MCP Server** | Plugin/extensión | Da nuevas herramientas a Claude |
| **Skill** | Comportamiento especializado | Claude actúa de forma específica |
| **Slash Command** | Atajo personalizado | Activa skills con un comando |
| **CLAUDE.md** | Archivo de reglas | Define comportamiento base |

---

## Glosario

| Término | Significado |
|---------|-------------|
| **MCP** | Model Context Protocol - Protocolo para extender Claude |
| **Server** | Un programa que provee funcionalidad (en este caso, a Claude) |
| **Skill** | Un modo o comportamiento especializado |
| **Slash Command** | Comando que empieza con `/` para activar funciones |
| **API Key** | Clave secreta para acceder a un servicio |
| **Plugin** | Extensión que agrega funcionalidad |
