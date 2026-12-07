# pesquerosenia.github.io

Web de la comunidad **Pesqueros en IA**: <https://pesquerosenia.github.io> (español) · <https://pesquerosenia.github.io/en/> (English).

Sitio estático con [Hugo](https://gohugo.io) 0.147, sin dependencias externas ni cookies. Se publica solo en GitHub Pages
con cada push a `main` (`.github/workflows/pages.yml`).

## Cómo actualizarla

| Qué | Dónde |
|---|---|
| Cursos (textos ES/EN, niveles, repos) | `data/cursos.yaml` — cada entrada genera su ficha en `/cursos/<id>/` |
| Vídeos y listas de YouTube | `data/clases.yaml` |
| Eventos | `data/eventos.yaml` |
| Textos de la interfaz | `i18n/es.yaml`, `i18n/en.yaml` |
| Páginas Comunidad y Sobre | `content/` |
| Estilos | `assets/css/main.css` |

Probar en local: `hugo server`.

Las ilustraciones de los cursos están dibujadas en código (SVG); no hay imágenes generadas con IA.
Los vídeos de YouTube se cargan desde `youtube-nocookie.com` solo al pulsar «reproducir».
