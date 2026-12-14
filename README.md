# Gloss Detail – Asistente de WhatsApp con IA y RAG

Asistente virtual que responde las consultas de los clientes de **Gloss Detail**, un emprendimiento de detailing de autos en Córdoba Capital.

Proyecto final del curso **AI Automation** (Coderhouse) – Santiago Monjo.

## Stack
- **n8n** (self-hosted en Docker)
- **Ollama** con `qwen2.5:7b` (chat) y `nomic-embed-text` (embeddings), corriendo en local
- **Supabase** (pgvector) como Vector Store para el RAG
- **Google Drive, Sheets y Gmail**
- **API de Open-Meteo** para el pronóstico de lluvia

> 🚧 En construcción: falta subir el workflow exportado, las capturas y la documentación completa (ROI, elección del modelo, manejo de errores y system prompt).
