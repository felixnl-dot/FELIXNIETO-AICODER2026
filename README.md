# FELIXNIETO-AICODER2026

Repositorio para la entrega final del curso **AI Automation (básico)**: Coderhouse, Comisión #97400.

**Alumno:** Félix Nieto

---

## Credenciales configuradas en n8n

La siguiente captura muestra la sección **Credentials** de n8n con las credenciales que usan los workflows del proyecto:

![Sección Credentials en n8n](Entregable4-FelixNieto-CapturaCredentials.png)

| Credencial | Tipo | Workflows que la usan |
|---|---|---|
| HubSpot account | HubSpot OAuth2 API | 1 |
| Gmail OAuth2 API | Gmail OAuth2 API | 8 |
| Google Sheets OAuth2 API | Google Sheets OAuth2 API | 8 |
| Slack account | Slack OAuth2 API | 3 |
| OpenAI account | OpenAI | 10 |

> Por seguridad, las credenciales no se incluyen en el repositorio. Los workflows exportados (`.json`) solo las referencian por nombre, así que al importarlos hay que crear y asignar las credenciales propias en n8n.

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Entrega Final - AI Automation - Comision #97400 - Felix Nieto.json` | Workflow final exportado de n8n |
| `checkpoint1_felix_nieto.json` | Workflow del checkpoint 1 |
| `checkpoint4_felix_nieto.json` | Workflow del checkpoint 4 |
| `Entrega Final – AI Automation (Comisión #97400) – Alumno_ Felix Nieto.pdf` / `.docx` | Documento de la entrega final |
| `Entrega final Coderhouse - NL.drawio.pdf` | Diagrama del flujo |
| `Entregable4-FelixNieto-CapturaCredentials.png` | Captura de la sección Credentials |
| `Grabación 2026-08-12 125228.mp4` / `Grabación 2026-08-12 125432.mov` | Grabaciones de la demo |
