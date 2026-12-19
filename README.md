# SEGURIDAD

Aplicación web (PWA) para redactar **actas de visita de coordinación de seguridad y salud** en obra y generar el documento Word.

**Versión 1.0** · 19/12/2026 · Autor: Javier Peña Alcalde

## Qué hace

- Datos de la obra y **validaciones del coordinador**: designación, aprobación del plan de seguridad y salud, apertura del centro de trabajo, libro de incidencias, libro de subcontratación y otras.
- **Check list** editable al inicio de cada acta (conforme / no conforme / no aplica).
- **Incidencias** con gravedad (observación, advertencia, reiteración, paralización), seguimiento entre actas (corregida, persiste, reiterar) y aviso del plazo de 24 h para remitir copia a la Inspección de Trabajo.
- Texto de cada incidencia preparado para transcribirlo al libro de incidencias.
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

Los datos se guardan en el propio dispositivo (IndexedDB). La librería `docx` (MIT) se carga desde internet solo al generar el Word.

## Licencia

MIT. © 2026 Javier Peña Alcalde.
