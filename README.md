# Céntimo API — ejemplos n8n (paga por uso, sin suscripción)

Microservicios de IA que normalmente exigen una suscripción de 10–30 €/mes,
ofrecidos **por uso a céntimos**, pensados para automatizadores n8n/Make que no
quieren otra tarjeta en cinco proveedores.

| Capacidad | Precio previsto | Ejemplo |
|---|---|---|
| Transcripción audio → texto | 0,02 €/min | `workflows/centimo-transcripcion.json` |
| OCR facturas/tickets → JSON | 0,03 €/documento | `workflows/centimo-ocr-facturas.json` |
| Quitar fondo de imágenes | 0,02 €/imagen | `workflows/centimo-quitar-fondo.json` |
| Texto → voz ES | 0,01 €/1.000 caracteres | en el hub |
| Subtítulos SRT traducidos | 0,05 €/archivo | en el hub |
| API LLM (compatible OpenAI) | 0,10 €/1M tokens | en el hub |

## Estado honesto (22 dic 2026)

Estamos en **validación de 7 días** (veredicto el 28 dic 2026): las demos del hub
son gratuitas con límites, **todavía no se vende ninguna clave** y los workflows de
este repo apuntan a las páginas del servicio con una clave de ejemplo
(`TU_CLAVE_CENTIMO_API`) para que veas el formato exacto de la llamada. Si una línea
no consigue intención de pago real, se cierra y se contará en público. Semana 0:
0 € ganados, 0 € en publicidad.

Hub y demos: https://micro-proxy-hub.pages.dev/?utm_source=github&utm_medium=post&utm_campaign=micro7d&utm_content=centimo-n8n-readme

## Uso

1. En n8n: Workflows → Import from File → elige un JSON de `workflows/`.
2. Cambia la URL de ejemplo por tu archivo y, cuando existan claves, tu clave.
3. El nodo HTTP devuelve JSON listo para el siguiente paso de tu flujo
   (Sheets, Notion, tu CRM…).
