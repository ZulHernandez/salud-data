# salud-data

Catálogo de cocteles de [¡Salud!](https://github.com/ZulHernandez/salud), servido como JSON estático vía [jsDelivr](https://www.jsdelivr.com/) (CDN gratuito sobre GitHub) para que la app no tenga que traer el catálogo empaquetado dentro de su JS.

## Cómo se genera `drinks.json`

No se edita este archivo a mano. Se sigue escribiendo el catálogo en `src/utils/drinks.js` dentro del repo de la app (con referencias directas a los vasos/licores, como hasta ahora), y se compila a este formato liviano corriendo, desde el repo de la app:

```
node scripts/build-drinks-data.mjs
```

Eso deja el resultado en `public/data/drinks.json` (usado también para desarrollar en local, sin depender de internet). Copia ese archivo aquí, revisa el diff, y súbelo con un commit a este repo.

## Publicar una actualización

jsDelivr cachea agresivamente los archivos servidos desde la rama `main` (hasta ~24h). Después de hacer push aquí, para que el sitio vea el cambio de inmediato, purga la caché con:

```
curl https://purge.jsdelivr.net/gh/ZulHernandez/salud-data@main/drinks.json
```

(Es un simple GET, no necesita nada más.)

## URL que usa la app

```
https://cdn.jsdelivr.net/gh/ZulHernandez/salud-data@main/drinks.json
```
