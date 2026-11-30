# 📊 Lector de Insights para Reuniones Ejecutivas (n8n + OpenAI + Google Docs + Sheets)

Este workflow en [n8n](https://n8n.io/) automatiza el análisis de documentos ejecutivos. Extrae contenido desde un archivo de Google Docs, lo procesa con el LLM para generar un resumen ejecutivo e insights clave, y finalmente guarda los resultados en una hoja de cálculo de Google Sheets para su consulta y seguimiento.

---

## ⚙️ Funcionalidades principales

- 📥 **Lectura automática de documentos en Google Docs**
- 🤖 **Generación de insights y resumen ejecutivo usando OpenAI (GPT-3.5 Turbo)**
- 📊 **Registro de resultados en Google Sheets con fecha y título del documento**
- ✅ Flujo 100% automatizable con posibilidad de escalarlo vía Webhook

---

## 🔁 Flujo de trabajo

```mermaid
graph LR
A[Manual Trigger] --> B[Leer Google Docs]
B --> C[Procesar con OpenAI]
C --> D[Guardar en Google Sheets]
```

---

## Configuración

1. Importa `Lector_insights_reunion.json` en n8n.
2. Reemplaza los valores de ejemplo por los tuyos:
   - `TU_ID_DE_GOOGLE_DOC`: ID del documento de Google Docs que se va a resumir.
   - `TU_ID_DE_GOOGLE_SHEET`: ID de la hoja de Google Sheets donde se guardan los resultados.
3. Crea y asigna las credenciales de Google Drive, Google Docs, Google Sheets y OpenAI. El archivo no trae secretos, solo los nombres de las credenciales.
