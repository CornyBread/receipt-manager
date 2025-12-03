Sistema de gestión de facturas con OCR e notificaciones

Aplicación que automatiza la recepción y el control de facturas: procesa imágenes con OCR para extraer campos (monto, fecha, proveedor), guarda el registro en una base de datos SQLite y envía notificaciones por correo con opciones para aprobar o rechazar.

Puntos clave:
- Procesamiento: se usa Tesseract (vía `ocr_engine.py`) y expresiones regulares para identificar datos relevantes.
- Persistencia: SQLite maneja el ciclo de vida de cada factura (por ejemplo, "En Proceso", "Aprobado", "Rechazado").
- Notificaciones: `notifications.py` envía correos HTML con enlaces que disparan la decisión en la API.
- API: backend con FastAPI para subir imágenes y recibir webhooks/acciones.

Requisitos principales:
- Python 3.8+
- Tesseract instalado en el sistema (no solo la librería Python).
- Cuenta de correo (por ejemplo Gmail) y contraseña de aplicación para SMTP.

Instalación rápida (PowerShell):
```
python -m venv venv
.\venv\Scripts\Activate
pip install -r requirements.txt
python run.py    # o: uvicorn main:app --reload
```

Configuración:
Crear un archivo `.env` con variables como `DATABASE_URL`, `SMTP_SERVER`, `SENDER_EMAIL`, `SENDER_PASSWORD` y `API_URL`.

Uso básico:
- Subir una imagen con `POST /api/upload`.
- Revisar la extracción y la notificación por correo.
- Aprobar o rechazar desde el correo para actualizar el estado en la BD.

Estructura resumida:
- `uploads/` para imágenes temporales
- `database.py`, `main.py`, `ocr_engine.py`, `notifications.py`
- `requirements.txt` y `run.py`

Problemas comunes:
- Si Tesseract no se encuentra, configurar `tesseract_cmd` en `ocr_engine.py`.
- Para SMTP use contraseña de aplicación y verifique la autenticación de dos factores.

Si prefieres, reemplazo el `README.md` original por esta versión parafraseada.
