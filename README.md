# salud-data

Catálogo de cocteles de [¡Salud!](https://github.com/ZulHernandez/salud), servido como JSON estático vía [jsDelivr](https://www.jsdelivr.com/) (CDN gratuito sobre GitHub) para que la app no tenga que traer el catálogo empaquetado dentro de su JS.

## Publicación automática

El repo de la app tiene un workflow (`.github/workflows/publish-drinks-data.yml`) que compila `drinks.json`, lo sube aquí y purga la caché de jsDelivr solo con hacer push a `main` en `salud` con cambios en `src/utils/drinks.js`, `glassware.js` o `licours.js`. Necesita el secret `SALUD_DATA_TOKEN` (un PAT con permiso de escritura sobre este repo) configurado en `salud`. Si ese workflow no está disponible, sigue el proceso manual de abajo.

## Cómo se genera `drinks.json` (manual)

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
