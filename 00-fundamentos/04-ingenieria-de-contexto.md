# Ingeniería de Contexto: De Prompts Sueltos a Sistemas Inteligentes

**Tiempo estimado:** 25-35 minutos

---

## El Problema con los Prompts Sueltos

Imagina esta situación:

```
Lunes:
Tú: "Eres un experto en mi negocio de limpieza. Dame ideas de marketing."
IA: [Respuesta genérica]

Martes:
Tú: "Eres un experto en mi negocio de limpieza. Ahora ayúdame con un contrato."
IA: [No recuerda nada del lunes]

Miércoles:
Tú: "Eres un experto en mi negocio de limpieza. Revisa este email."
IA: [Empieza desde cero otra vez]
```

**Cada vez tienes que explicar todo de nuevo.** Es agotador e ineficiente.

---

## La Solución: Ingeniería de Contexto

En lugar de repetir información en cada prompt, **pre-cargas** el conocimiento una vez y lo reutilizas siempre.

```
Antes: 100 prompts × explicación repetida = mucho trabajo
Después: 1 documento de contexto + 100 prompts cortos = eficiencia
```

**Esto es Ingeniería de Contexto:** diseñar sistemas de información que hacen a la IA más útil para TU caso específico.

---

## Nivel 1: El Documento de Contexto

Lo más simple: un documento que describes TU situación completa.

### Ejemplo: Mi Negocio en Un Documento

```markdown
# Contexto de Mi Negocio: BrilloTotal

## Información Básica
- Nombre: BrilloTotal Servicios de Limpieza
- Ubicación: Guadalajara, México
- Años operando: 2 años
- Empleados: Solo yo (por ahora)

## Servicios
- Limpieza de oficinas (servicio principal - 80% ingresos)
- Limpieza de departamentos (20% ingresos)
- Limpieza post-construcción (ocasional)

## Clientes Actuales
- 5 oficinas con contrato mensual
- Precio promedio: $3,500 MXN/mes por oficina
- Frecuencia: 3 veces por semana

## Mi Situación Actual
- Trabajo 10+ horas diarias
- Quiero crecer pero no sé si contratar
- Presupuesto limitado para marketing
- No tengo página web, solo WhatsApp Business

## Mis Metas
- Corto plazo: Conseguir 3 clientes más
- Mediano plazo: Contratar 1 empleado
- Largo plazo: Tener equipo de 5 personas

## Mis Fortalezas
- Clientes muy satisfechos (0 cancelaciones en 2 años)
- Puntualidad y confiabilidad
- Atención personalizada

## Mis Debilidades
- No sé de marketing digital
- Me cuesta poner precios altos
- No tengo procesos documentados
```

### Cómo Usarlo

```
Prompt:
"Lee el documento adjunto con el contexto de mi negocio.
Basándote en esa información, [tu pregunta específica]"
```

En ChatGPT o Claude, pegas el documento al inicio de la conversación o lo subes como archivo.

---

## Nivel 2: Documentos Especializados

Crea documentos diferentes para diferentes propósitos:

### Documento: Mis Servicios y Precios

```markdown
# Catálogo de Servicios BrilloTotal

## Limpieza de Oficinas
| Tamaño | Frecuencia | Precio Mensual |
|--------|------------|----------------|
| Pequeña (<50m²) | 2x semana | $2,500 |
| Pequeña (<50m²) | 3x semana | $3,500 |
| Mediana (50-100m²) | 2x semana | $4,000 |
| Mediana (50-100m²) | 3x semana | $5,500 |
| Grande (>100m²) | Cotización | Personalizado |

## Qué Incluye
- Limpieza de pisos (barrido, trapeado)
- Limpieza de baños
- Vaciado de basura
- Limpieza de escritorios (superficie)
- Limpieza de vidrios interiores

## Qué NO Incluye (costo extra)
- Limpieza de alfombras profunda
- Limpieza de vidrios exteriores
- Limpieza post-evento
```

### Documento: Preguntas Frecuentes de Clientes

```markdown
# Preguntas Frecuentes de Clientes

## "¿Ustedes traen los productos?"
Sí, incluimos todos los productos de limpieza en el precio.
Usamos productos profesionales biodegradables.

## "¿Qué pasa si no estamos satisfechos?"
Regresamos el mismo día o al día siguiente para corregir
sin costo adicional.

## "¿Tienen seguro?"
Sí, contamos con seguro de responsabilidad civil.

## "¿Cómo acceden a la oficina?"
Opciones: 1) Nos dan llave/código, 2) Alguien nos abre,
3) Limpiamos en horario de oficina.

## "¿Pueden limpiar en fines de semana?"
Sí, con un cargo adicional del 20%.
```

---

## Nivel 3: El Sistema CLAUDE.md

Cuando empiezas a programar con IA (que veremos pronto), usarás un archivo llamado **CLAUDE.md** que le dice a la IA:

- Quién eres y qué proyecto es este
- Qué tecnologías usas
- Qué reglas debe seguir
- Qué patrones debe usar
- Qué errores debe evitar

**Este es el corazón del AI Project Playbook** - lo aprenderás en detalle cuando empieces a crear proyectos.

Por ahora, entiende el concepto: **en lugar de repetir instrucciones, las escribes una vez y la IA las lee automáticamente.**

---

## Por Qué Esto es Tan Poderoso

### Sin Ingeniería de Contexto:

```
Tú: "Escribe un email para un cliente que quiere cancelar"
IA: [Email genérico que no suena a tu negocio]
```

### Con Ingeniería de Contexto:

```
[La IA ya leyó tu documento de contexto, tono, valores, etc.]

Tú: "Escribe un email para un cliente que quiere cancelar"
IA: [Email que menciona tu garantía, usa tu tono, ofrece
     las soluciones específicas que tú ofreces]
```

---

## Los 3 Tipos de Contexto

### 1. Contexto Estático
Información que rara vez cambia:
- Tu historia de negocio
- Tus valores y misión
- Tu catálogo de servicios
- Tus políticas

### 2. Contexto Dinámico
Información que cambia frecuentemente:
- Clientes actuales
- Proyectos en curso
- Promociones vigentes
- Disponibilidad

### 3. Contexto de Tarea
Información específica para una tarea:
- El email del cliente al que respondes
- El documento que quieres revisar
- El problema específico que quieres resolver

---

## Ejercicio Práctico: Crea Tu Documento de Contexto

Usa esta plantilla para crear el documento de contexto de TU negocio:

```markdown
# Contexto de Mi Negocio: [NOMBRE]

## Información Básica
- Nombre del negocio:
- Qué hace:
- Ubicación:
- Tiempo operando:
- Tamaño del equipo:

## Mis Clientes
- ¿Quiénes son? (tipo de cliente):
- ¿Cuántos tengo actualmente?:
- ¿Qué problema les resuelvo?:

## Mi Situación Actual
- ¿Qué está funcionando bien?:
- ¿Qué me está costando trabajo?:
- ¿Qué quisiera lograr en los próximos 3 meses?:

## Mi Estilo de Comunicación
- Tono preferido (formal/casual/técnico):
- Palabras o frases que uso frecuentemente:
- Cosas que nunca diría:

## Información Adicional Relevante
- (cualquier otra cosa que una IA debería saber para ayudarte)
```

**Guarda este documento.** Lo usarás constantemente.

---

## Cómo Escalar: De Documentos a Sistemas

```
Nivel 1: Un documento de contexto
         ↓
Nivel 2: Múltiples documentos especializados
         ↓
Nivel 3: CLAUDE.md para proyectos de código
         ↓
Nivel 4: Reference Guides + Slash Commands
         ↓
Nivel 5: Agentes personalizados con conocimiento propio
```

El playbook que tienes te llevará del nivel 3 al 5. Los fundamentos (niveles 1-2) los estás aprendiendo ahora.

---

## El Concepto Clave: RAG (Retrieval-Augmented Generation)

Cuando tus documentos de contexto son muy grandes o tienes muchos, necesitas un sistema que:

1. **Guarde** tus documentos en una base de datos especial
2. **Busque** automáticamente la información relevante para cada pregunta
3. **Inyecte** esa información en el prompt antes de responder

Esto se llama **RAG** (Generación Aumentada por Recuperación).

```
Sin RAG:
"¿Cuánto cuesta la limpieza de oficina grande?"
→ La IA no sabe (o inventa)

Con RAG:
"¿Cuánto cuesta la limpieza de oficina grande?"
→ El sistema busca en tu catálogo
→ Encuentra: "Grande (>100m²) = Cotización personalizada"
→ La IA responde con tu información real
```

**Esto es lo que hace posible crear agentes que conocen TODO sobre tu negocio.**

Aprenderás a construir esto más adelante en el playbook.

---

## Conectando con el Playbook

Lo que acabas de aprender es la base teórica de varios conceptos del playbook:

| Concepto Fundamentos | Equivalente en Playbook |
|---------------------|------------------------|
| Documento de contexto | CLAUDE.md |
| Documentos especializados | Reference Guides |
| Prompts reutilizables | Slash Commands |
| RAG | Context Engineering avanzado |

Cuando llegues a esas secciones del playbook, ya entenderás el "por qué" detrás de cada herramienta.

---

## Preguntas para Reflexionar

1. ¿Qué información repites constantemente cuando usas ChatGPT/Claude?
2. ¿Qué documentos de tu negocio serían útiles para que la IA los conociera?
3. ¿Qué preguntas te hacen tus clientes que podrían responderse automáticamente?

---

## Siguiente Paso

Ahora que entiendes los conceptos, vamos a configurar tu entorno de trabajo para que puedas empezar a crear proyectos reales.

**[05-setup-ide.md](05-setup-ide.md)** - Configurando Tu Laboratorio

---

## Resumen

- **Ingeniería de Contexto** = Diseñar sistemas de información para hacer la IA más útil
- **Documentos de Contexto** = Información pre-cargada sobre tu situación
- **CLAUDE.md** = El documento maestro para proyectos de código
- **RAG** = Sistema que busca información relevante automáticamente
- **La clave**: Escribir una vez, reutilizar siempre
