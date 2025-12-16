# Ingeniería de Prompts: El Arte de Dar Instrucciones

**Tiempo estimado:** 30-40 minutos (incluye ejercicios prácticos)

---

## ¿Por Qué Importa Cómo Preguntas?

La diferencia entre un usuario promedio y uno experto de IA no es inteligencia - es **cómo comunican lo que necesitan**.

```
Usuario promedio:    "Hazme un logo"
Usuario experto:     "Actúa como diseñador gráfico. Necesito 3 conceptos
                      de logo para una empresa de limpieza llamada
                      'BrilloTotal'. Estilo: moderno y minimalista.
                      Colores: azul y blanco. Describe cada concepto
                      en detalle para que un diseñador pueda crearlo."
```

**Mismo LLM. Resultados completamente diferentes.**

---

## Los 5 Elementos de un Buen Prompt

### 1. ROL - ¿Quién debe ser la IA?

Darle un rol a la IA cambia dramáticamente sus respuestas.

```
Sin rol:
"¿Cómo manejo clientes difíciles?"

Con rol:
"Eres un experto en servicio al cliente con 20 años de experiencia
en pequeñas empresas de servicios. ¿Cómo manejo clientes difíciles?"
```

**Roles útiles para tu negocio:**
- "Eres un contador especializado en pequeñas empresas"
- "Eres un experto en marketing digital con bajo presupuesto"
- "Eres un abogado que explica contratos en lenguaje simple"
- "Eres un mentor de negocios práctico y directo"

---

### 2. CONTEXTO - ¿Cuál es la situación?

Mientras más contexto des, mejor será la respuesta.

```
Sin contexto:
"¿Cómo cobro más?"

Con contexto:
"Tengo una microempresa de limpieza de oficinas en Ciudad de México.
Llevo 2 años operando. Tengo 5 clientes fijos que me pagan $3,000
pesos mensuales cada uno. Quiero aumentar mis precios pero me da
miedo perder clientes. ¿Cómo puedo hacerlo?"
```

**Contexto útil incluye:**
- Tu industria/negocio
- Tu ubicación
- Tu situación actual
- Tus limitaciones (tiempo, dinero, conocimiento)
- Lo que ya has intentado

---

### 3. TAREA - ¿Qué necesitas exactamente?

Sé específico sobre lo que quieres que haga.

```
Vago:
"Ayúdame con mi negocio"

Específico:
"Crea un email de seguimiento para enviar a clientes potenciales
que pidieron cotización hace 1 semana y no han respondido.
Tono: profesional pero amigable. Longitud: máximo 100 palabras.
Incluye un llamado a la acción claro."
```

**Verbos de acción claros:**
- "Lista..." (para obtener opciones)
- "Compara..." (para analizar alternativas)
- "Explica..." (para entender conceptos)
- "Crea..." (para generar contenido)
- "Analiza..." (para revisar información)
- "Resume..." (para condensar información)
- "Traduce..." (para cambiar idioma/formato)

---

### 4. FORMATO - ¿Cómo quieres la respuesta?

Especifica cómo quieres que se presente la información.

```
Sin formato:
"Dame ideas para promocionar mi negocio"

Con formato:
"Dame 5 ideas para promocionar mi negocio de limpieza.
Para cada idea incluye:
- Nombre de la estrategia
- Costo aproximado (bajo/medio/alto)
- Tiempo de implementación
- Resultado esperado
Ordénalas de más fácil a más difícil de implementar."
```

**Formatos útiles:**
- Listas numeradas
- Tablas comparativas
- Paso a paso
- Pros y contras
- Plantillas para llenar
- Scripts/guiones

---

### 5. RESTRICCIONES - ¿Qué límites hay?

Define qué debe evitar o respetar.

```
Sin restricciones:
"Escribe un post para redes sociales"

Con restricciones:
"Escribe un post para Instagram sobre mis servicios de limpieza.
- Máximo 150 palabras
- No uses palabras en inglés
- Incluye 3-5 hashtags relevantes en español
- Tono: cercano pero profesional
- NO menciones precios
- Incluye un emoji al inicio y al final"
```

---

## La Fórmula Completa

```
[ROL] + [CONTEXTO] + [TAREA] + [FORMATO] + [RESTRICCIONES]
```

### Ejemplo Completo:

```
Eres un experto en marketing para pequeñas empresas de servicios [ROL].

Tengo una empresa de limpieza de oficinas con 5 clientes actuales.
Quiero conseguir 3 clientes nuevos este mes. Mi presupuesto para
marketing es de $2,000 pesos. No tengo página web ni mucha
presencia en redes sociales [CONTEXTO].

Crea un plan de acción para conseguir nuevos clientes [TAREA].

Preséntalo como una lista de 5-7 acciones concretas. Para cada
acción incluye: qué hacer, costo, y tiempo requerido [FORMATO].

Enfócate solo en estrategias que pueda implementar yo solo,
sin contratar a nadie. Nada que requiera conocimientos técnicos
avanzados [RESTRICCIONES].
```

---

## Técnicas Avanzadas de Prompting

### 1. Few-Shot (Aprendizaje con Ejemplos)

Muéstrale ejemplos de lo que quieres.

```
Necesito descripciones de productos para mi tienda.

Ejemplo de lo que quiero:
Producto: Jabón artesanal de lavanda
Descripción: "Sumérgete en la calma. Nuestro jabón de lavanda,
hecho a mano con aceites esenciales puros, transforma tu ducha
en un spa. Hidrata, relaja y deja tu piel suave todo el día."

Ahora crea descripciones similares para:
1. Jabón de menta
2. Jabón de rosa
3. Jabón de cítricos
```

---

### 2. Chain of Thought (Cadena de Pensamiento)

Pídele que piense paso a paso.

```
Quiero decidir si debo contratar un empleado o seguir solo.

Piensa paso a paso:
1. Primero, analiza los pros y contras de cada opción
2. Luego, considera mi situación actual (5 clientes, trabajo 10 horas/día)
3. Después, calcula los costos de contratar vs. rechazar trabajo
4. Finalmente, dame tu recomendación con justificación
```

**Frases útiles:**
- "Piensa paso a paso"
- "Razona antes de responder"
- "Explica tu proceso de pensamiento"
- "Primero analiza, luego concluye"

---

### 3. Role-Play (Juego de Roles)

Simula conversaciones o situaciones.

```
Vamos a practicar una negociación.

Tú serás un cliente difícil que quiere un descuento del 30%
en mis servicios de limpieza. Sé persistente pero realista.

Yo seré yo mismo, tratando de mantener mi precio o dar
máximo 10% de descuento.

Empecemos. Tú inicias la conversación pidiendo el descuento.
```

---

### 4. Iteración y Refinamiento

No te conformes con la primera respuesta.

```
Primera respuesta: "Aquí está el email que pediste..."

Tú: "Buena base, pero hazlo más corto y más directo.
     Elimina las frases de relleno."

Segunda respuesta: "Aquí está la versión revisada..."

Tú: "Perfecto el tono. Ahora agrega una línea que
     mencione nuestra garantía de satisfacción."
```

**Frases útiles para iterar:**
- "Hazlo más [corto/largo/formal/casual]"
- "Enfócate más en [aspecto específico]"
- "Elimina [lo que sobra]"
- "Agrega [lo que falta]"
- "Dame 3 alternativas diferentes"

---

### 5. Prompt Negativo

Dile qué NO quieres.

```
Escribe una propuesta de servicios para un cliente potencial.

NO incluyas:
- Lenguaje demasiado formal o corporativo
- Palabras en inglés
- Promesas exageradas
- Más de 200 palabras
- Viñetas o listas (quiero párrafos fluidos)
```

---

## Errores Comunes y Cómo Evitarlos

### Error 1: Prompts Demasiado Vagos

❌ "Dame ideas"

✅ "Dame 5 ideas de contenido para Instagram para mi negocio de limpieza. Enfócate en mostrar el antes/después de trabajos."

---

### Error 2: Asumir que la IA Sabe Todo

❌ "Basándote en mi negocio, ¿qué debo hacer?"

✅ "Mi negocio es [descripción completa]. Basándote en esta información, ¿qué debo hacer?"

---

### Error 3: Pedir Demasiado en Un Solo Prompt

❌ "Crea mi plan de negocio completo, logo, página web, estrategia de marketing, proyecciones financieras y plan de contratación."

✅ Divide en prompts separados:
1. "Primero, ayúdame a definir mi propuesta de valor..."
2. "Ahora, vamos con la estrategia de marketing..."
3. "Siguiente, las proyecciones financieras..."

---

### Error 4: No Iterar

❌ Aceptar la primera respuesta aunque no sea perfecta

✅ "Buena base, pero [ajuste específico]..."

---

### Error 5: No Dar Contexto Suficiente

❌ "¿Es buena idea?"

✅ "Contexto: [situación]. Estoy considerando [opción]. Mis preocupaciones son [X, Y, Z]. ¿Es buena idea y por qué?"

---

## Plantillas Listas para Usar

### Plantilla 1: Resolver un Problema

```
Eres un [experto relevante].

Situación: [describe tu problema actual]
Lo que he intentado: [qué has probado]
Mi objetivo: [qué quieres lograr]
Limitaciones: [tiempo, dinero, recursos]

Dame un plan de acción de 5 pasos máximo para resolver esto.
```

---

### Plantilla 2: Crear Contenido

```
Crea [tipo de contenido] para [audiencia].

Tema: [de qué trata]
Tono: [formal/casual/inspirador/etc.]
Longitud: [específica]
Debe incluir: [elementos necesarios]
Debe evitar: [elementos a excluir]

[Ejemplo de estilo si tienes uno]
```

---

### Plantilla 3: Tomar una Decisión

```
Necesito decidir entre [Opción A] y [Opción B].

Contexto de mi situación:
[Describe tu situación actual]

Criterios importantes para mí (en orden de prioridad):
1. [Criterio 1]
2. [Criterio 2]
3. [Criterio 3]

Analiza ambas opciones contra estos criterios y dame una
recomendación clara con justificación.
```

---

### Plantilla 4: Aprender Algo Nuevo

```
Quiero aprender [tema] desde cero.

Mi contexto:
- Nivel actual: [principiante/intermedio/etc.]
- Tiempo disponible: [X horas por semana]
- Objetivo: [para qué lo quiero]
- Estilo de aprendizaje: [visual/práctico/teórico]

Crea un plan de aprendizaje de [X semanas] con:
- Temas a cubrir por semana
- Recursos recomendados (gratis si es posible)
- Ejercicios prácticos
- Hitos para medir progreso
```

---

## Ejercicio Práctico

### Ejercicio 1: Transforma estos Prompts

Toma cada prompt malo y mejóralo usando la fórmula completa.

**Prompt malo 1:** "Ayuda con clientes"

Tu versión mejorada:
```
[Escribe aquí]
```

**Prompt malo 2:** "Necesito un contrato"

Tu versión mejorada:
```
[Escribe aquí]
```

**Prompt malo 3:** "Ideas de negocio"

Tu versión mejorada:
```
[Escribe aquí]
```

---

### Ejercicio 2: Tu Primer Prompt Completo

Piensa en un problema real de tu negocio y escribe un prompt usando todos los elementos.

```
[ROL]


[CONTEXTO]


[TAREA]


[FORMATO]


[RESTRICCIONES]

```

Ahora pruébalo en ChatGPT o Claude y observa el resultado.

---

## Siguiente Paso

Ya sabes cómo comunicarte con LLMs de forma efectiva. Ahora vamos a aprender algo más poderoso: **cómo darle a la IA conocimiento sobre TU proyecto específico**.

**[04-ingenieria-de-contexto.md](04-ingenieria-de-contexto.md)** - De Prompts a Sistemas

---

## Resumen: Tu Checklist de Prompting

Antes de enviar un prompt, verifica:

- [ ] ¿Le di un ROL claro?
- [ ] ¿Incluí suficiente CONTEXTO?
- [ ] ¿La TAREA es específica y clara?
- [ ] ¿Definí el FORMATO de respuesta que quiero?
- [ ] ¿Especifiqué RESTRICCIONES importantes?
- [ ] ¿Estoy listo para ITERAR si es necesario?
