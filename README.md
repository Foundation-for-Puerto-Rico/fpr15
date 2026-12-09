# Iniciativas FPR · 15 aniversario

Página pública con las 14 iniciativas que FPR presenta en su 15 aniversario (9 de diciembre de 2026). Cada pancarta lleva un QR que abre la página en la sección de su iniciativa.

- Sitio: https://foundation-for-puerto-rico.github.io/fpr15/
- Enlace de cada QR: `https://foundation-for-puerto-rico.github.io/fpr15/#<id>`

## Identificadores de las secciones

Los QR impresos usan estos identificadores. No los cambies después de imprimir: un QR con un identificador que ya no existe abre la página al principio.

| # | Iniciativa | `id` |
|---|---|---|
| 1 | Ruta Patrimonial del Azúcar | `ruta-azucar` |
| 2 | Distritos Culturales y Creativos del Este (Humacao y Luquillo) | `humacao-luquillo` |
| 3 | Guía para reactivar activos patrimoniales (caso Central Roig) | `central-roig` |
| 4 | Asset Watch PR (línea base) | `baseline` |
| 5 | ERSV | `ersv` |
| 6 | MaaS | `maas` |
| 7 | CDERE | `cdere` |
| 8 | Academias de Turismo del Este | `tourism-academy` |
| 9 | VEPM | `vepm` |
| 10 | Impacta PR | `voluntariado` |
| 11 | Foundation Fellows Program | `fellows` |
| 12 | PDFA | `pdfa` |
| 13 | Segundo Cerebro de FPR (Second Brain) | `second-brain` |
| 14 | PR-MOS | `pr-mos` |

## Cómo editar el contenido

Todo el texto vive en `content.json`. Para cambiarlo desde GitHub:

1. Abre `content.json` y haz clic en el ícono del lápiz (**Edit this file**).
2. Cambia el texto entre comillas. Cada iniciativa tiene su versión en español (`_es`) y en inglés (`_en`).
3. Haz clic en **Commit changes**.

Trece iniciativas siguen el diseño de su pancarta (dBoard). Su texto está dentro de `"board"`, organizado en secciones (`sections`) y bloques (`blocks`) en el mismo orden que la pancarta. Dentro del texto, `**así**` pone negritas y `==así==` resalta en color.

La página se actualiza en uno o dos minutos. Si la página deja de cargar después de un cambio, el archivo tiene un error de formato, por lo general una coma o unas comillas de más o de menos. Revierte el último cambio desde el historial del archivo.

Para quitar una iniciativa de la lista sin borrar su página, añade `"hidden": true,` debajo de su `"id"`. Su QR (`#id`) sigue abriendo la página. Hoy PR-MOS está así.

Las fotos están en `assets/img/`. Hoy están ocultas: la primera línea de `content.json` dice `"photos": false`. Para mostrarlas otra vez, cámbiala a `"photos": true`. Usa solo fotos con permiso de publicación y comprímelas a unos 1200 px de ancho.

## Ver la página en tu computadora

```bash
python3 -m http.server 8615
```

Luego abre http://localhost:8615.

## Orden y colores de las iniciativas

La portada presenta primero la Visión Estratégica de la Región Este (ERSV) y agrupa las demás iniciativas según sus cuatro pilares. Cada pilar tiene un color de la marca. Los pilares están en `content.json`, dentro de `"pillars"`, y cada uno tiene su nombre, una descripción breve, un color (`tone`) y un ícono:

| Pilar | `id` | Color |
|---|---|---|
| Transportación y movilidad | `pilar-movilidad` | azul |
| Atracciones | `pilar-atracciones` | amarillo |
| Capital humano | `pilar-capital-humano` | verde |
| Gobernanza | `pilar-gobernanza` | rojo |
| Datos y conocimiento para todo Puerto Rico (sirve a los cuatro pilares) | `transversal` | gris oscuro |

Cada iniciativa indica su pilar en `"pillar"`. La ERSV usa `"feature"`, que la pone primero en una tarjeta destacada. Su descripción breve en la portada está en `brief_es` y `brief_en`. El orden de las iniciativas en `content.json` es el orden en que aparecen.

## Redes sociales en el pie de página

El pie de página muestra el logo, un ícono que lleva a foundationforpuertorico.org y los íconos de las redes de FPR. Los enlaces están en `content.json`, dentro de `"social"`. Cada red tiene su nombre (`label`), su ícono (`icon`: `facebook`, `instagram`, `youtube`, o `linkedin`) y su enlace (`url`).

## Agenda y panelistas

La agenda vive en `content.json`, dentro de `"event"`. La página muestra un bloque por sesión (AM y PM), cada uno con su agenda en orden:

- `sessions`: las dos sesiones y sus partes, en orden. Cada parte tiene un `kind`: `opening` (bienvenida), `documentary`, `panel` (apunta a un panel por su clave), `showcase` o `text`.
- `opening`: quiénes dan la bienvenida y los mensajes de apertura. Una parte `opening` muestra a todas estas personas, o solo a las que nombra su lista `speakers` (por ejemplo, `"speakers": ["Zulmarie Urrutia"]`).
- `documentary`: la descripción breve del documental (`summary`) y lo que se ve al tocar **Leer más** (actos, voces y nota).
- `panels`: cada panel (`am1`, `am2`, `pm1`, `pm2`) con su título, una descripción breve (`summary`), el resto del texto para **Leer más** (`more`; una línea en blanco separa párrafos), quien modera y los panelistas.

Cada persona tiene `name`, su cargo (`title_es` y `title_en`) y su foto en `photo`. Para cambiar una foto, sube un `.jpg` cuadrado (mínimo 300 × 300 px) a `assets/img/panelistas/` con el nombre de esta tabla. Si falta la foto, el círculo muestra las iniciales.

| Persona | Archivo |
|---|---|
| Patsy Ramírez-Arroyo | `patsy-ramirez-arroyo.jpg` |
| Jon Borschow | `jon-borschow.jpg` |
| Zulmarie Urrutia | `zulmarie-urrutia.jpg` |
| Yalixa Rivera Cruz | `yalixa-rivera-cruz.jpg` |
| Dra. Yogani Govender | `yogani-govender.jpg` |
| Annie Mayol | `annie-mayol.jpg` |
| César Santos | `cesar-santos.jpg` |
| Luis López | `luis-lopez.jpg` |
| Alma Frontera | `alma-frontera.jpg` |
| Hon. Juan Carlos «Tato» García Padilla | `juan-carlos-tato-garcia-padilla.jpg` |
| Hon. Miguel Romero | `miguel-romero.jpg` |
| Lcda. Karen Mojica Franceschi | `karen-mojica-franceschi.jpg` |
| Javier de Jesús | `javier-de-jesus.jpg` |
| Ema Marrero | `emarielys-marrero.jpg` |
| Joanisabel González | `joanisabel-gonzalez.jpg` |
| Jorge Pérez | `jorge-perez.jpg` |
| Alberto Bacó | `alberto-baco.jpg` |
| Manuel «Manolo» Cidre | `manuel-manolo-cidre-medina.jpg` |
| Carlos J. Ríos | `carlos-rios.jpg` |
| Yolanda Rodríguez | `yolanda-rodriguez.jpg` |
| Ing. Lucy Crespo | `lucy-crespo.jpg` |
| Glorimar Ripoll | `glorimar-ripoll.jpg` |
| Manuel Calderón | `manuel-calderon.jpg` |
| José Pérez Betancourt | `jose-perez-betancourt.jpg` |
