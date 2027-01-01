# Agente documental local

**Estado:** primera versión (0.1.0) · **Código:** privado

Aplicación para consultar documentos y generar informes en Markdown con apoyo de un modelo local.

## Flujo

Carga PDF con texto, DOCX, TXT, Markdown o CSV UTF-8; permite formular una pregunta, revisar los fragmentos recuperados y guardar un informe.

## Tecnología

Python, interfaz web local y Ollama para ejecutar el modelo. Hay una API externa opcional con confirmación por consulta.

## Alcance

La versión inicial no tiene OCR ni búsqueda semántica. Los fragmentos son evidencia recuperada, no verificación automática de la respuesta.

El repositorio incluye pruebas del flujo y validaciones; no se ejecutaron en esta revisión.
