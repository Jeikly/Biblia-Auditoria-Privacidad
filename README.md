# Biblia de Auditoría de Sistemas · Privacidad y Protección de Datos

Aplicación web de consulta rápida para el auditor de sistemas. Tema asignado: **Grupo 12 · Privacidad y Protección de Datos (ISO/IEC 27701, GDPR y Ley 1581 de 2012)**.

- **Universidad:** UniSalamanca · Ingeniería de Sistemas
- **Asignatura:** SEP079 Auditoría de Sistemas
- **Docente:** Mauricio Javier Bertel Domínguez
- **Integrante:** Jeikly Anderson Torres Castro

**Demo en línea:** https://jeikly.github.io/Biblia-Auditoria-Privacidad/

## Qué hace

- **Buscador dinámico:** filtra en tiempo real por palabra clave, artículo (ej. `art 33`), numeral (ej. `7.2.5`) o concepto. No distingue tildes ni mayúsculas y resalta las coincidencias.
- **Índice de 49 palabras clave:** al hacer clic en una se muestran solo sus fichas.
- **47 fichas** que cubren la Ley 1581 de 2012, el Decreto 1377 de 2013, el GDPR y la ISO/IEC 27701. Cada ficha tiene los 5 campos:
  1. Norma / numeral / apartado
  2. Objetivo de control
  3. Evidencia esperada en auditoría
  4. Prueba o técnica recomendada (inspección, indagación, observación, re-ejecución, CAATs)
  5. Riesgo asociado
- **Filtros** por marco normativo y por técnica de auditoría.

## Cómo ejecutarla

No necesita instalación ni servidor: es un solo archivo HTML con CSS y JavaScript.

1. Descarga o clona el repositorio: `git clone https://github.com/Jeikly/Biblia-Auditoria-Privacidad.git`
2. Abre `index.html` en cualquier navegador.

O entra directamente a la demo publicada con GitHub Pages.

## Tecnología

HTML5, CSS3 y JavaScript sin dependencias. Las fichas están en el arreglo `FICHAS` dentro de `index.html`.

> Referencias ISO/IEC 27701 según la edición 2019. Contenido de síntesis con fines académicos.
