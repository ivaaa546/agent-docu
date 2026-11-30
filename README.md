# 📚 Docu AI — Chat con Documentos mediante RAG Local

**Docu AI** es una aplicación web full-stack estructurada como monorepo que implementa una arquitectura **RAG (Retrieval-Augmented Generation)** local. Permite cargar documentos Markdown, indexarlos vectorialmente en SQLite y conversar con ellos en tiempo real.

---

## ✨ Características Principales

- 🧠 **Arquitectura RAG Local:** Búsqueda semántica precisa sobre tus propios documentos Markdown.
- ⚡ **Streaming en Tiempo Real:** Respuestas fluidas token por token mediante **Server-Sent Events (SSE)**.
- 🗄️ **Base de Datos Vectorial Embebida:** Uso de **SQLite + `sqlite-vec`** sin necesidad de servidores externos complejos.
- 🤖 **Google GenAI:** Generación de embeddings y respuestas contextualizadas con modelos Gemini.
- 📦 **Arquitectura Monorepo:** Separación limpia entre cliente web y servidor backend.

---

## 🛠️ Stack Tecnológico

- **Frontend:** Web App moderna con soporte de streaming SSE
- **Backend:** Node.js / TypeScript
- **Base de Datos Vectorial:** SQLite + `sqlite-vec`
- **IA & Embeddings:** Google GenAI SDK (Gemini)

---

## 🚀 Instalación y Uso Local

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/ivaaa546/agent-docu.git
   cd agent-docu
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno:**
   Crea un archivo `.env` con tu clave de Google Gemini:
   ```env
   GEMINI_API_KEY=tu_api_key_de_gemini
   ```

4. **Ejecutar en desarrollo:**
   ```bash
   npm run dev
   ```
