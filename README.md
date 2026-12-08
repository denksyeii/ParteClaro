# ParteClaro — Planificador PyME con Agente IA

Aplicación web para planificar costos, precios en pesos chilenos (CLP), proveedores y flujo de caja de un emprendimiento, respaldada por un backend FastAPI conectado a Gemini y búsqueda web.

## Estructura del proyecto

- `backend/`: API FastAPI (`research_agent.py`) que sirve el frontend y expone `/health` y `/api/agent/*`.
- `frontend/`: Interfaz web estática (`index.html`, `styles.css`, `tailwind.config.js`, `app.js`).
- `.env`: Variables de entorno locales (ignorado por Git; usa `.env.example` como plantilla).

## Instalación

1. Crea y activa un entorno virtual:
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # Linux/macOS:
   source .venv/bin/activate
   ```

2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```

3. Configura tus variables de entorno copiando `.env.example` a `.env` y agregando tu clave de Gemini:
   ```bash
   cp .env.example .env
   ```

## Levantar el proyecto

```bash
python -m uvicorn backend.research_agent:app --reload --host 0.0.0.0 --port 8000
```

Luego abre `http://localhost:8000` en tu navegador.
