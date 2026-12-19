# SEGURIDAD

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

Aplicación web (PWA) para redactar **actas de visita de coordinación de seguridad y salud** en obra y generar el documento Word.

**Versión 1.3** · 19/12/2026 · Autor: Javier Peña Alcalde

## Qué hace

- Datos de la obra y **validaciones del coordinador**: estudio o estudio básico, designación, aprobación del plan de seguridad y salud (con sus modificaciones), apertura del centro de trabajo, libro de incidencias, libro de subcontratación y otras.
- **Check list** editable al inicio de cada acta (conforme / no conforme / no aplica).
- **Incidencias** con gravedad (observación, advertencia, reiteración, paralización), seguimiento entre actas (corregida, persiste, reiterar) y aviso del plazo de 24 h para remitir copia a la Inspección de Trabajo.
- Notificación de cada anotación al contratista afectado y a los representantes de sus trabajadores; registro de paralizaciones (alcance, comunicaciones y reanudación).
- Texto de cada incidencia preparado para transcribirlo al libro de incidencias.
- **Reuniones de coordinación** (inicial y periódica) con contador propio (R1, R2…), tabla de asistentes con firma, orden del día editable y acuerdos.
- **Vista previa** del documento antes de generar el Word.
- Observaciones, órdenes y fotos con marcas, como en ACTAS.
- Copia de seguridad automática en carpeta y exportación/importación en JSON.

## Archivos

| Archivo | Función |
|---|---|
| `index.html` | Aplicación completa |
| `manifest.json` | Datos de instalación (PWA) |
| `sw.js` | Service worker |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |

## Datos y privacidad

Los datos se guardan en el propio dispositivo (IndexedDB). Las librerías `docx` y `docx-preview` (MIT) se cargan desde internet solo al generar el Word o la vista previa.

## Licencia

MIT. © 2026 Javier Peña Alcalde.
