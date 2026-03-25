# FastAPI Gemini API

Este proyecto es una API construida con FastAPI que utiliza `google-genai` para conectarse a los modelos de inteligencia artificial de Gemini.

## Instalación

1. Clona este repositorio.
2. Crea un entorno virtual: `python -m venv venv`
3. Activa el entorno virtual:
   - Linux/Mac: `source venv/bin/activate`
   - Windows: `.\venv\Scripts\activate`
4. Instala las dependencias: `pip install -r requirements.txt`
5. Crea un archivo `.env` en la raíz del proyecto y añade tu API Key:
   `GEMINI_API_KEY="tu_clave_aqui"`

## Ejecución

Para iniciar el servidor de desarrollo, ejecuta el siguiente comando:

```bash
uvicorn main:app --reload