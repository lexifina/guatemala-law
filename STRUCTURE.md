# Estructura / Structure

| Carpeta / Folder | Contenido / What it holds |
| --- | --- |
| `constitucion/` | Constitución Política de la República de Guatemala (1985, con las reformas de 1993) |
| `codigos/<código>/` | Códigos: Civil, Penal, Procesal Penal, Procesal Civil y Mercantil, de Trabajo, de Comercio, Municipal, de Salud y otros, p. ej. `codigos/codigo-civil/` |
| `decretos/<año>/<número>-<objeto>/` | Decretos del Congreso de la República (las leyes), p. ej. `decretos/1996/101-96-ley-forestal/` |
| `decretos-ley/<año>/<número>-<objeto>/` | Decretos-ley de los gobiernos de facto |
| `acuerdos-gubernativos/<año>/<número>-<objeto>/` | Acuerdos gubernativos (reglamentos del Presidente de la República) |
| `acuerdos-ministeriales/<año>/<número>-<objeto>/` | Acuerdos ministeriales |
| `acuerdos-legislativos/<año>/<número>-<objeto>/` | Acuerdos legislativos del Congreso |
| `acuerdos/<año>/<número>-<objeto>/` | Otros acuerdos (sin indicación del órgano en la fuente) |
| `resoluciones/<año>/<número>-<objeto>/` | Resoluciones |
| `otros/<año>/<objeto>/` | Otros actos normativos |

El año es el del número del acto (`90-97` es de 1997) o, si el número no lo lleva, el de su publicación. Cada carpeta de
un acto tiene un archivo por artículo (`art-001.md`; los códigos de más de 900 artículos se reparten en subcarpetas
`articulos-0001-0500/` ... para no pasar de 1.000 entradas por carpeta), `titulos.md` con los libros, títulos,
capítulos y secciones, y un `README.md` con la lista de disposiciones. Un acto sin artículos numerados tiene un solo
`texto.md`.

The year is the one in the act's number (`90-97` is of 1997) or, when the number carries none, the year of
publication. Each act folder holds one file per article, `titulos.md` with its headings and a `README.md` listing the
files; codes of more than 900 articles are split into `articulos-0001-0500/` ... sub-folders so that no folder holds
more than 1,000 entries.

## Fechas / Dates

Cada versión es un commit fechado a las 12:00 de America/Guatemala (UTC-6) del día en que entró en vigor, repetido en
el trailer `In-force:`; `In-force-basis:` dice de dónde viene ese día. Por regla general, la ley empieza a regir ocho
días después de su publicación íntegra en el Diario Oficial (el Diario de Centro América), salvo que ella misma amplíe
o restrinja ese plazo (Ley del Organismo Judicial, Decreto 2-89, art. 6): se usa la disposición de vigencia del propio
acto cuando la tiene (el mismo día, el día siguiente o N días después de su publicación, o un día fijo), y si no, la
publicación más ocho días. Un acto sin día de publicación fiable, o cuya vigencia depende de un plazo en días hábiles,
en meses o de una condición, no se incluye. Una edición consolidada (con sus reformas incorporadas) se fecha en el día
hasta el cual está actualizada. Antes de 1970 (que git no puede guardar) el commit lleva la fecha 1970-01-01 y el día
real en el asunto y en `In-force:`. Ninguna fecha es el día de descarga.

`Source-status: secondary copy (...)` marks a text taken from FAOLEX (FAO) or WIPO Lex because the official hosts
(congreso.gob.gt, dca.gob.gt, oj.gob.gt) do not answer from here without a challenge; `Text-source: publisher OCR`
marks a text layer the publisher made by OCR (no OCR is run here).
