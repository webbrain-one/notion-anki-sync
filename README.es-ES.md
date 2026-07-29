# Complemento de Anki💗Notion

Es un complemento de [Anki](https://apps.ankiweb.net/) que carga listas desplegables (toggle lists) de [Notion](https://notion.so) como notas en un mazo especificado.

[![Supported versions](https://img.shields.io/badge/python-3.8%20%7C%203.9-blue)](https://github.com/9dogs/notion-anki-sync)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Codestyle: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## Cómo funciona

Demo corta y guía de configuración: [Enlace de YouTube](https://www.youtube.com/watch?v=5juto4BQSYc)

![TLDR](tldr.png)

- Proporcionas un conjunto de IDs de páginas de Notion para exportar.
- Cada bloque de "lista desplegable" (toggle list) de Notion se convertirá en una nota de Anki.
- El título del bloque desplegable será la parte frontal y su contenido será la parte posterior.
- La línea que comienza con `#tags` se analizará como etiquetas.
- Ignora los desplegables colocando el símbolo ❕ delante del título del desplegable (escribe ":!" en Notion y selecciona el blanco).

Se pueden añadir huecos (clozes) mediante bloques de `code` en los títulos de los desplegables. La parte posterior será ignorada (excepto las etiquetas).

La sincronización puede funcionar en segundo plano o puede activarse manualmente desde el submenú `Notion` en la sección `Tools`. Ten en cuenta que la sincronización en segundo plano **no elimina** ninguna nota; si deseas eliminar las notas obsoletas, activa `Load and remove obsolete` desde el submenú.

## Requisitos

### Token de la API de Notion

Para obtener el **token de la API de Notion**, inicia sesión en Notion a través de un navegador (asumiendo Chrome aquí), luego presiona `Ctrl+Shift+I` para abrir las Herramientas de Desarrollador, ve a la pestaña "Application" y busca `token_v2` bajo "Cookie" a la izquierda.

### IDs de página de Notion

Para obtener el **ID de página de Notion**, abre la página en un navegador y observa la barra de direcciones. Los 32 caracteres alfanuméricos después del título de la página son el ID de la página:
`https://www.notion.so/notion_user/My-Learning-Book-8a775ee482ab43732abc9319add819c5`
➡ `8a775ee482ab43732abc9319add819c5`

Edita el archivo de configuración del complemento desde Anki: `Tools ➡ Add-ons ➡ Notion Toggles Loader ➡ Config`
```json
{
  "debug": false,
  "sync_every_minutes": 30,
  "anki_target_deck": "Notion Sync",
  "notion_token": "<your_notion_token_here>",
  "notion_namespace": "<your_notion_username_here>",
  "notion_pages": [
    {
      "page_id": "<page_id1>",
      "recursive": false
    },
    {
      "page_id": "<page_id2>",
      "recursive": true
    }
  ]
}
```

## Problemas conocidos y limitaciones

Internamente, el complemento inicia la exportación de las páginas de Notion a HTML y luego analiza el HTML para crear las notas. Dado que se utiliza una API de Notion no pública, el complemento puede dejar de funcionar sin previo aviso.

- Por ahora, no se puede usar LaTeX y texto plano en el mismo hueco (cloze): Notion los coloca en etiquetas `code` separadas, lo que provoca la creación de dos bloques de huecos.

- Algunos bloques desplegables aparecen vacíos al exportar, lo que genera notas de Anki vacías. El problema está del lado de Notion (y ellos son conscientes de ello).

## Parámetros de configuración

- `debug`: `bool [por defecto: false]` — habilita el registro de depuración en un archivo.
- `sync_every_minutes`: `int [por defecto: 30]` — intervalo de sincronización automática en minutos. Establece en 0 para desactivar la sincronización automática.
- `anki_target_deck`: `str [por defecto: "Notion Sync"]` — el mazo donde se añadirán las notas cargadas.
- `notion_token`: `str [por defecto: None]` — token de la APIv2 de Notion.
- `notion_namespace`: `str [por defecto: None]` — espacio de nombres de Notion (tu nombre de usuario) para formar las URLs de origen.
- `notion_pages`: `array [por defecto: [] ]` — Lista de páginas de Notion desde las cuales exportar notas.


## Inspiración

Este proyecto está inspirado en el excelente [Notion to Anki](https://github.com/alemayhu/Notion-to-Anki).
