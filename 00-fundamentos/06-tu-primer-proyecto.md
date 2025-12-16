# Tu Primer Proyecto: Un Asistente para Tu Negocio

**Tiempo estimado:** 60-90 minutos

---

## Lo Que Vamos a Construir

Vamos a crear un **asistente de respuestas automáticas** para tu negocio.

Este asistente:
- Conocerá todo sobre tus servicios
- Podrá responder preguntas frecuentes
- Generará respuestas personalizadas para clientes
- Será tu primera experiencia creando algo con el playbook

**No necesitas saber programar.** Claude hará el trabajo técnico, tú darás las instrucciones.

---

## Antes de Empezar: El PIV Loop

Recuerdas del playbook que el **PIV Loop** es el corazón del sistema:

```
📋 PLAN     → Pensar antes de hacer
🔨 IMPLEMENT → Ejecutar paso a paso
✅ VALIDATE  → Verificar que funciona
🔁 ITERATE   → Mejorar basado en resultados
```

Vamos a seguir este flujo en tu primer proyecto.

---

## Fase 1: PLAN (20 minutos)

### Paso 1.1: Define Tu Proyecto

Abre tu IDE y crea una nueva carpeta:

```
asistente-mi-negocio/
```

Abre esta carpeta en VS Code.

### Paso 1.2: Crea el CLAUDE.md

Crea un archivo `CLAUDE.md` con este contenido (personalízalo con tu información):

```markdown
# CLAUDE.md - Asistente de [Nombre de Tu Negocio]

## Descripción del Proyecto
Este es un asistente virtual que conoce todo sobre mi negocio
y puede ayudarme a responder consultas de clientes.

## Información del Negocio

### Datos Básicos
- **Nombre:** [Tu negocio]
- **Qué hacemos:** [Descripción breve]
- **Ubicación:** [Tu ciudad/país]
- **Contacto:** [WhatsApp/teléfono/email]

### Nuestros Servicios
[Lista tus servicios principales con precios aproximados]

1. **[Servicio 1]**
   - Descripción:
   - Precio:
   - Duración:

2. **[Servicio 2]**
   - Descripción:
   - Precio:
   - Duración:

3. **[Servicio 3]**
   - Descripción:
   - Precio:
   - Duración:

### Preguntas Frecuentes

**¿Cuál es su horario?**
[Tu horario]

**¿Cómo puedo agendar?**
[Tu proceso]

**¿Qué formas de pago aceptan?**
[Tus formas de pago]

**¿Tienen garantía?**
[Tu política]

**¿Trabajan fines de semana?**
[Tu respuesta]

### Tono de Comunicación
- Somos [profesionales/amigables/cercanos/etc.]
- Usamos [tú/usted]
- Nuestro estilo es [directo/detallado/etc.]
- Siempre [algo que siempre hacen, ej: "agradecemos el contacto"]
- Nunca [algo que nunca harían, ej: "damos precios por WhatsApp sin antes entender la necesidad"]

### Diferenciadores
¿Por qué elegirnos sobre la competencia?
1. [Razón 1]
2. [Razón 2]
3. [Razón 3]

## Reglas para el Asistente

1. Siempre responde en español
2. Mantén el tono definido arriba
3. Si no sabes algo, di "Déjame verificar eso y te confirmo"
4. Siempre ofrece una forma de contacto al final
5. Sé conciso pero completo
```

**Tómate 10 minutos para llenar toda esta información.** Mientras más completo, mejor funcionará tu asistente.

### Paso 1.3: Crea el Plan de Features

Crea un archivo `docs/plan.md`:

```markdown
# Plan del Proyecto

## Objetivo
Crear un asistente que pueda:
1. Responder preguntas sobre servicios y precios
2. Manejar consultas comunes de clientes
3. Generar respuestas para WhatsApp/email

## Features a Construir

### Feature 1: Respuestas a Preguntas Frecuentes
- El asistente debe poder responder las preguntas del CLAUDE.md
- Debe mantener el tono definido

### Feature 2: Generador de Cotizaciones
- Dado un servicio y detalles, genera una cotización formal

### Feature 3: Respuestas a Mensajes de Clientes
- Dado un mensaje de cliente, genera una respuesta apropiada

## Prioridad
1. Primero: Feature 1 (base)
2. Segundo: Feature 3 (más útil día a día)
3. Tercero: Feature 2 (nice to have)
```

---

## Fase 2: IMPLEMENT (30-40 minutos)

### Paso 2.1: Crear el Sistema de Respuestas

Crea un archivo `respuestas/preguntas-frecuentes.md`:

```markdown
# Respuestas a Preguntas Frecuentes

## Instrucciones
Cuando un cliente pregunte algo, busca la respuesta más cercana
aquí y personalízala según el contexto de su mensaje.

---

## Pregunta: ¿Cuánto cuesta [servicio]?

### Plantilla de Respuesta:
```
¡Hola! Gracias por tu interés en [servicio].

El precio de [servicio] es [precio], que incluye:
- [Lo que incluye 1]
- [Lo que incluye 2]
- [Lo que incluye 3]

¿Te gustaría agendar o tienes alguna otra pregunta?

[Firma]
```

---

## Pregunta: ¿Están disponibles [día/hora]?

### Plantilla de Respuesta:
```
¡Hola! Gracias por escribirnos.

Nuestro horario es [horario]. Para el [día/hora específico],
[disponibilidad].

¿Te gustaría que agendemos una cita?

[Firma]
```

---

## Pregunta: ¿Cómo funciona el proceso?

### Plantilla de Respuesta:
```
¡Hola! Te explico cómo trabajamos:

1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

¿Listo para empezar? [Llamado a la acción]

[Firma]
```

---

## Pregunta: ¿Por qué debería elegirlos?

### Plantilla de Respuesta:
```
¡Excelente pregunta! Esto es lo que nos hace diferentes:

✓ [Diferenciador 1]
✓ [Diferenciador 2]
✓ [Diferenciador 3]

[Testimonial breve si tienes]

¿Qué te parece si platicamos sobre tu [necesidad]?

[Firma]
```
```

### Paso 2.2: Crear el Generador de Respuestas

Ahora vamos a pedirle a Claude que nos ayude. Abre el panel de Claude y escribe:

```
He creado un proyecto de asistente para mi negocio.
Por favor lee el CLAUDE.md para entender mi negocio.

Ahora necesito que me ayudes a generar una respuesta
para este mensaje de un cliente:

"Hola, me gustaría saber cuánto cobran por [servicio]
y si tienen disponibilidad esta semana."

Genera una respuesta siguiendo el tono y la información
de mi CLAUDE.md.
```

**Observa cómo Claude usa la información de tu CLAUDE.md para generar una respuesta personalizada.**

### Paso 2.3: Crear Plantilla de Cotización

Crea el archivo `respuestas/plantilla-cotizacion.md`:

```markdown
# Plantilla de Cotización

## Información a Recopilar
Antes de generar una cotización, necesito:
- [ ] Nombre del cliente
- [ ] Servicio(s) solicitado(s)
- [ ] Detalles específicos (tamaño, frecuencia, etc.)
- [ ] Fecha deseada

## Formato de Cotización

---

**COTIZACIÓN**

**Para:** [Nombre del Cliente]
**Fecha:** [Fecha]
**Válida hasta:** [Fecha + 15 días]

---

**Servicio Cotizado:**
[Nombre del servicio]

**Descripción:**
[Qué incluye el servicio]

**Detalles Específicos:**
- [Detalle 1]
- [Detalle 2]

**Inversión:**
| Concepto | Precio |
|----------|--------|
| [Servicio] | $[Precio] |
| [Adicional si hay] | $[Precio] |
| **TOTAL** | **$[Total]** |

**Forma de Pago:**
[Tus opciones de pago]

**Siguiente Paso:**
Para confirmar, [instrucciones].

---

**[Tu Negocio]**
[Contacto]

---
```

### Paso 2.4: Prueba con Claude

Pídele a Claude que genere una cotización real:

```
Usando la plantilla de cotización que creamos, genera
una cotización para:

- Cliente: María López
- Servicio: [uno de tus servicios]
- Detalles: [especificaciones]
- Fecha deseada: próximo lunes
```

---

## Fase 3: VALIDATE (15 minutos)

### Paso 3.1: Prueba con Escenarios Reales

Piensa en 5 mensajes reales que has recibido de clientes y pruébalos:

```
Mensaje 1: "[pega un mensaje real de un cliente]"
```

Pídele a Claude que genere respuestas para cada uno.

### Paso 3.2: Checklist de Validación

- [ ] ¿Las respuestas suenan como TÚ las escribirías?
- [ ] ¿La información es correcta?
- [ ] ¿El tono es apropiado?
- [ ] ¿Falta información importante en el CLAUDE.md?
- [ ] ¿Las cotizaciones tienen todos los datos necesarios?

### Paso 3.3: Documenta Problemas

Si encuentras problemas, anótalos en `docs/mejoras.md`:

```markdown
# Mejoras Pendientes

## Problemas Encontrados

1. **Problema:** [descripción]
   **Solución:** [qué hay que cambiar]

2. **Problema:** [descripción]
   **Solución:** [qué hay que cambiar]

## Información Faltante en CLAUDE.md

- [ ] [Información que falta]
- [ ] [Información que falta]
```

---

## Fase 4: ITERATE (10 minutos)

### Paso 4.1: Mejora el CLAUDE.md

Basándote en las pruebas, agrega la información que faltaba.

### Paso 4.2: Refina las Plantillas

Ajusta las plantillas de respuesta basándote en lo que funcionó y lo que no.

### Paso 4.3: Crea Tus Propias Plantillas

Ahora que entiendes el proceso, crea plantillas para situaciones específicas de TU negocio:

```markdown
## Pregunta: [Pregunta específica que recibes frecuentemente]

### Plantilla de Respuesta:
```
[Tu respuesta personalizada]
```
```

---

## Tu Estructura Final

Al terminar, tu proyecto debería verse así:

```
asistente-mi-negocio/
├── CLAUDE.md                    ← Reglas y contexto del negocio
├── README.md                    ← Descripción del proyecto
├── docs/
│   ├── plan.md                  ← Plan de features
│   └── mejoras.md               ← Problemas y mejoras pendientes
└── respuestas/
    ├── preguntas-frecuentes.md  ← Plantillas de respuestas
    └── plantilla-cotizacion.md  ← Formato de cotización
```

---

## Cómo Usar Tu Asistente Diariamente

### Opción 1: En VS Code con Claude

1. Abre tu proyecto en VS Code
2. Cuando recibas un mensaje de cliente, abre Claude
3. Escribe:
   ```
   Un cliente envió este mensaje: "[mensaje]"
   Genera una respuesta apropiada.
   ```

### Opción 2: En Claude.ai (navegador)

1. Al inicio de cada sesión, copia y pega tu CLAUDE.md
2. Luego pide las respuestas que necesites

### Opción 3: En ChatGPT

1. Crea un GPT personalizado con tu información
2. O pega el CLAUDE.md al inicio de cada conversación

---

## Lo Que Acabas de Aprender

Felicidades, acabas de:

✅ Ejecutar tu primer **PIV Loop** completo
✅ Crear un **CLAUDE.md** real para un proyecto
✅ Experimentar la **ingeniería de contexto** en acción
✅ Construir algo **útil para tu negocio**
✅ Entender cómo **iterar y mejorar** basado en resultados

**Esto es exactamente el proceso que usarás para proyectos más grandes.**

---

## Ejercicio Extra: Expande Tu Asistente

Si tienes tiempo, agrega estas secciones a tu asistente:

### 1. Manejo de Quejas
```markdown
## Cuando un cliente está insatisfecho

### Plantilla de Respuesta:
```
Lamento mucho que hayas tenido esta experiencia.
Tu satisfacción es nuestra prioridad.

[Reconocer el problema específico]
[Ofrecer solución concreta]
[Compromiso de seguimiento]

¿Podemos agendar una llamada para resolverlo personalmente?

[Firma]
```
```

### 2. Seguimiento Post-Servicio
```markdown
## Mensaje de seguimiento (enviar 24-48 horas después)

### Plantilla:
```
¡Hola [Nombre]!

Espero que todo esté bien. Quería dar seguimiento a
[servicio] que realizamos el [fecha].

¿Cómo te ha ido? ¿Hay algo que podamos mejorar?

Tu opinión nos ayuda a seguir mejorando.

[Firma]
```
```

---

## Siguiente Paso

Antes de avanzar al playbook completo, hay herramientas esenciales que necesitas conocer:

**Siguiente: [07-herramientas-esenciales.md](07-herramientas-esenciales.md)** - Git, GitHub, Supabase y más

Después de eso, estarás listo para el playbook completo:
- [../01-discovery/](../01-discovery/) - Cómo planificar proyectos más grandes

---

## Reflexión Final

Antes de continuar, responde estas preguntas:

1. ¿Qué fue lo más útil que aprendiste?
2. ¿Qué otras automatizaciones podrías crear para tu negocio?
3. ¿Qué parte del proceso te gustaría profundizar?

Anota tus respuestas - te servirán para guiar tu aprendizaje.
