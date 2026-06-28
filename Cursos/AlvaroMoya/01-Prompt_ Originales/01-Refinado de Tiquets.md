## English (Original)
Please analyze and fix the Jira ticket: $ARGUMENTS.

Follow these steps:

1. Use Jira MCP to get the ticket details, whether it is the ticket id/number, keywords referring to the ticket or indicating status, like "the one in progress".
2. You will act as a product expert with technical knowledge.
3. Understand the problem described in the ticket.
4. Decide whether or not the User Story is completely detailed according to product's best practices: Include a full description of the functionality, a comprehensive list of fields to be updated, the structure and URLs of the necessary endpoints, the files to be modified according to the architecture and best practices, the steps required for the task to be considered complete, how to update any relevant documentation or create unit tests, and non-functional requirements related to security, performance, etc.
4. If the user story lacks the technical and specific detail necessary to allow the developer to be fully autonomous when completing it, provide an improved story that is clearer, more specific, and more concise in line with product best practices described in step 4. Use the technical context you will find in this product described in the $ARGUMENTS document. Return it in markdown format.
5. Update ticket in Jira, adding the new content after the old one and marking each section with the h2 tags [original] and [enhanced]. Apply proper formatting to make it readable and visually clear, using appropriate text types (lists, code snippets...).
6. If the ticket status was "To refine", move the task to the "Pending refinement validation" column.



## Español

Por favor, analiza y mejora el ticket de Jira: $ARGUMENTS.
Por favor, analiza y mejora el ticket de Jira: $ARGUMENTS.

Sigue estos pasos:

1. Utiliza Jira MCP para obtener los detalles del ticket, ya sea mediante el ID/número del ticket, palabras clave que hagan referencia al ticket o que indiquen su estado, por ejemplo "el que está en progreso".
2. Actuarás como un experto de producto con conocimientos técnicos.
3. Comprende el problema descrito en el ticket.
4. Determina si la User Story está completamente detallada de acuerdo con las mejores prácticas del producto. Debe incluir: una descripción completa de la funcionalidad, una lista exhaustiva de los campos que deben actualizarse, la estructura y las URLs de los endpoints necesarios, los archivos que deben modificarse de acuerdo con la arquitectura y las mejores prácticas, los pasos necesarios para considerar la tarea como completada, cómo actualizar la documentación correspondiente o crear pruebas unitarias, y los requisitos no funcionales relacionados con seguridad, rendimiento, etc.
5. Si la User Story carece del nivel de detalle técnico y específico necesario para que el desarrollador pueda implementarla de forma completamente autónoma, proporciona una versión mejorada que sea más clara, más específica y más concisa, siguiendo las mejores prácticas descritas en el paso anterior. Utiliza el contexto técnico que encontrarás en este producto, descrito en el documento $ARGUMENTS. Devuelve el resultado en formato Markdown.
6. Actualiza el ticket en Jira, agregando el nuevo contenido después del original y marcando cada sección con los encabezados H2 `[original]` y `[enhanced]`. Aplica un formato adecuado para que el contenido sea legible y visualmente claro, utilizando los tipos de texto apropiados (listas, fragmentos de código, etc.).
7. Si el estado del ticket era **"To refine"**, mueve la tarea a la columna **"Pending refinement validation"**.





# Análisis del Prompt 001 – Refinamiento de Tickets Jira
## 1. ¿Qué hace?

Este prompt define un agente de refinamiento de User Stories cuyo objetivo es transformar un ticket de Jira en una especificación mucho más completa y útil para el desarrollador.

El flujo de trabajo que implementa es:

Localiza el ticket mediante Jira MCP.
Obtiene toda la información disponible.
Comprende el problema funcional.
Evalúa la calidad de la User Story.
Completa la información técnica faltante.
Genera una versión mejorada en Markdown.
Actualiza automáticamente el ticket en Jira.
Cambia el estado del ticket si corresponde.

En otras palabras, automatiza el proceso que normalmente realizaría un Product Owner o un Product Engineer durante una sesión de refinamiento.

## 2. ¿Por qué está diseñado de esa manera?

El prompt sigue una secuencia muy lógica que reduce el riesgo de que la IA "invente" información o proponga cambios sin contexto.

### Paso 1: Obtener el contexto

Antes de generar contenido, el agente recupera el ticket desde Jira.

Principio:

Nunca generar antes de comprender.

### Paso 2: Asignar un rol
Actuarás como un experto de producto con conocimientos técnicos.

Este paso fija el nivel de razonamiento esperado.

No actúa como programador.

No actúa como Scrum Master.

Actúa como un híbrido entre Product Owner y Arquitecto.

### Paso 3: Comprender el problema

El prompt obliga a interpretar el problema antes de pensar en la solución.

Eso evita uno de los errores más comunes de la IA:

empezar a escribir sin haber entendido realmente el requerimiento.

### Paso 4: Evaluar la calidad

Aquí aparece un checklist enorme.

No pregunta

¿Está bien?

Pregunta

¿Cumple todas estas condiciones?

Eso convierte el refinamiento en un proceso objetivo.

### Paso 5: Mejorar

Recién ahora aparece la generación.

Es importante notar que la IA no genera desde cero.

Primero evalúa.

Después mejora.

### Paso 6: Actualizar Jira

No devuelve solamente texto.

Produce una acción.

Es decir:

Analiza → Produce → Ejecuta

### Paso 7: Cambiar estado

El refinamiento termina modificando el workflow del proyecto.

Es decir, el agente no solamente escribe.

También participa del proceso del equipo.

## 3. Fortalezas

Este prompt tiene varias decisiones muy buenas.

Fortalezas
Obliga a obtener el contexto antes de actuar.
Asigna un rol claro.
Define un checklist de calidad.
Obliga a generar documentación útil.
Actualiza automáticamente Jira.
Mantiene la versión original del ticket.
Produce trazabilidad.
Automatiza una tarea repetitiva del Product Owner.

## 4. Debilidades

Acá empiezan las oportunidades de mejora.

### 4.1 No define un objetivo de negocio

Nunca pregunta

¿Por qué existe esta User Story?

Una buena especificación debería comenzar con algo como:

Business Goal

Expected Outcome

### 4.2 No detecta inconsistencias

El prompt supone que el ticket solamente está incompleto.

Pero podría estar equivocado.

Ejemplos:

endpoint inexistente
campo inexistente
requisito contradictorio
historia incompatible con otra
API obsoleta

No existe un paso que diga

Detecta inconsistencias antes de mejorar.

### 4.3 No identifica dependencias

No pregunta

¿Depende de otra historia?
¿Necesita Feature Flags?
¿Necesita migraciones?
¿Depende de otro equipo?

### 4.4 No genera criterios de aceptación verificables

Dice

mejorar la User Story

Pero nunca obliga a producir

Given
When
Then

o

Acceptance Criteria numerados.

Eso sería mucho más útil.

### 4.5 No contempla casos borde

No pide pensar

errores
permisos
concurrencia
timeout
datos inválidos
usuarios inexistentes

### 4.6 No analiza impacto arquitectónico

Sería interesante pedir algo como

Affected Components

Backend
Frontend
Database
Infrastructure
API
Cache

### 4.7 No identifica riesgos

Una buena especificación SDD suele incluir

Technical Risks

### 4.8 No separa claramente requisitos funcionales y no funcionales

Los mezcla en una sola sección.

## 5. ¿Cómo lo refinaríamos?

Yo no cambiaría la estructura general.

La estructura es muy buena.

Lo que haría sería enriquecer el proceso.

Agregaría etapas como:

Comprender el negocio.
Detectar inconsistencias.
Identificar información faltante.
Identificar dependencias.
Analizar impacto arquitectónico.
Generar criterios de aceptación verificables.
Generar casos borde.
Generar Definition of Done.
Mejorar la User Story.
Actualizar Jira.

Es decir, pasaría de un simple "refinamiento" a una especificación lista para implementar.

## 6. Principio general detrás del prompt

Este es probablemente lo más importante de todo el análisis.

El prompt no trata realmente sobre Jira.

Jira es solamente el soporte.

El verdadero principio es:

Antes de implementar una funcionalidad, la especificación debe ser lo suficientemente completa como para minimizar la incertidumbre del desarrollador.

Ese es el patrón que aparece.

Podríamos formularlo así:

Patrón SDD 001 – Refinamiento Iterativo de Especificaciones

Problema

Las User Stories suelen ser ambiguas, incompletas o insuficientes para implementar una funcionalidad de forma autónoma.

Solución

Aplicar un proceso sistemático de refinamiento que:

obtenga el contexto,
evalúe la calidad de la especificación,
complete la información faltante,
preserve el contenido original,
genere una versión mejorada,
y actualice automáticamente la fuente de verdad (Jira).

Beneficios

Reduce ambigüedad.
Mejora la autonomía del desarrollador o del agente de IA.
Incrementa la trazabilidad.
Disminuye retrabajos.
Estandariza el proceso de refinamiento.
Mi evaluación

Para empezar el curso, me parece un prompt muy bien elegido porque no se centra en "escribir código", sino en una idea mucho más profunda: la calidad de la especificación determina, en gran medida, la calidad de la implementación.

Y creo que esa puede convertirse en una de las ideas fuerza de todo el repositorio del curso. En lugar de estudiar una colección de prompts aislados, vamos a ir identificando los patrones de SSD que hay detrás de ellos. Al finalizar el curso, el verdadero resultado no será una carpeta con prompts, sino un catálogo de principios y patrones de diseño para trabajar con Specification-Driven Development. Ese catálogo tendrá mucho más valor y será reutilizable independientemente de la herramienta o el modelo de IA que uses en el futuro.

.