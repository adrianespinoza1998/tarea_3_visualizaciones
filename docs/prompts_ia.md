
# Prompts del proyecto — Tarea 3: Visualizaciones

Propósito: Repositorio central para almacenar, documentar y versionar los prompts (peticiones a modelos de IA) utilizados en este proyecto.

Estructura del archivo:

- **Meta:** Información del documento (autor, fecha, versión).
- **Plantilla de prompt:** Formato recomendado para cada prompt.
- **Entradas:** Lista de prompts registrados (cada entrada sigue la plantilla).

---

## Plantilla de prompt (usar para nuevas entradas)

- **Título:** Breve nombre del prompt
- **ID:** Identificador único (opcional)
- **Fecha:** Fecha de creación
- **Autor:** Nombre o alias de quien creó el prompt
- **Contexto / Proyecto:** Breve contexto donde se usa el prompt
- **Prompt (texto raw):** El texto tal cual enviado al modelo
- **Objetivo / Salida esperada:** Qué respuesta esperamos obtener
- **Parámetros / Instrucciones adicionales:** Temperatura, longitud, formato, etc.
- **Etiquetas:** Palabras clave para búsqueda
- **Notas / Revisiones:** Cambios, versiones, observaciones

---

## Entradas registradas

### 1) Prompt inicial — Generación del documento base
- **ID:** 001
- **Fecha:** 9 de diciembre de 2025
- **Autor:** Usuario
- **Contexto / Proyecto:** Tarea 3 — Visualizaciones (repositorio local)
- **Prompt (texto raw):**

```
Generame el documento base para guardar los prompts usados en este proyecto, usando como primer prompt este mismo prompt (See <attachments> above for file contents. You may not need to search or read the file again.)
```
- **Herramienta / Modelo:** GPT-5 mini Copilot

---

## Buenas prácticas

- Nombrar cada prompt con un título claro y una fecha.
- Conservar el prompt original sin alteraciones en la sección `Prompt (texto raw)`.
- Añadir ejemplos de entrada/salida si el prompt se usa repetidamente.
- Versionar el archivo y añadir mensajes de commit descriptivos (ej.: "docs: agregar prompt inicial").

---

## Cómo añadir un nuevo prompt

1. Copiar la **Plantilla de prompt** y rellenar los campos.
2. Añadir una nueva entrada bajo `## Entradas registradas` con su ID y metadatos.
3. Hacer commit y push (si corresponde) con mensaje claro.

---

Archivo generado automáticamente a partir de la solicitud del usuario.

