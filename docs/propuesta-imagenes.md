# Imágenes del catálogo

Las fotos están en `img/` con nombres listos para URL (minúsculas, sin tildes ni espacios, extensión `.jpg`). El valor de la columna **Foto** de la planilla es el nombre del archivo, por ejemplo `flan.jpg`. Las mayúsculas importan: `build.py` busca el archivo con el nombre exacto.

## Selección final

| Producto | Foto (columna Foto) |
|---|---|
| Pasta Salad | `ensalada.jpg` |
| Tarta de brócoli espinaca y ricota | `tartas.jpg` (banco de imágenes) |
| Tarta de pollo y espinaca | `tartas.jpg` (banco de imágenes) |
| Tarta de verduras | `tartas.jpg` (banco de imágenes) |
| Tarta de JYQ | `tarta-jyq.jpg` |
| Flancito casero con caramelo | `flan.jpg` |
| Tarta vasca en lata | `tarta-vasca.jpg` |
| Risotto de hongos | `risotto-hongos.jpg` |
| Risotto de calabaza | `risotto-calabaza.jpg` |
| Chipa rellenos de hongos | `chipa-relleno-hongos.jpg` |

`tartas.jpg` es una foto grupal de varias tartas. Se usa en las tartas sin foto propia hasta tener fotos específicas.

## Formato de las fotos

Cada card muestra la foto en una zona 4:3 (`aspect-ratio: 4 / 3` en `plantilla/index.html`), así que las fotos de `img/` están recortadas a 4:3 y achicadas a 800×600 px, JPG calidad 82 (menos de 150 KB cada una).

Las versiones sin recortar están en `img/backup/` con el mismo nombre. `build.py` no publica esa carpeta. Para volver a una versión original, copiá el archivo de `img/backup/` sobre `img/`.

## Productos sin foto

Wok de Pollo, Spaghetti italiano, Pastel de pollo, Risotto de remolacha, Chipa relleno de vacío, Chipa panceta y queso ahumado, Chipa rellenos de bondiola, Chipa clásico, Mini foccaccias, Pan de masa madre, Sopa de calabaza, Sopa de choclo y Sopa de arvejas. Se muestran con el emoji hasta que haya foto.

## Fuera de esta entrega

- **Catering:** la UI del catálogo y del catering todavía no muestra imágenes. Las fotos pensadas para el catering (budines, hummus, lemon pie, sanguchito de milanesa) se descartaron y se pueden volver a subir cuando se diseñe esa UI.
- **Fotos sin producto en el catálogo:** las milanesas de pollo y la tarta de humita se descartaron.
- **Fotos `PHOTO-*`:** descartadas, no están en el repo.

## Equivalencia con los nombres originales

| Nombre original | Nombre actual |
|---|---|
| `Ensalada.jpg` | `ensalada.jpg` |
| `Tartas(1).jpg` | `tartas.jpg` |
| `Tarta J&Q(1).jpg` | `tarta-jyq.jpg` |
| `Flan.jpg` | `flan.jpg` |
| `Tarta vasca(1).jpg` | `tarta-vasca.jpg` |
| `Risotto(1).JPEG` | `risotto-hongos.jpg` |
| `Risotto.jpg` | `risotto-calabaza.jpg` |
| `Chipa relleno de hongo.jpg` | `chipa-relleno-hongos.jpg` |
