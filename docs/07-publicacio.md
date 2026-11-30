# Publicació i desplegament

## Compilació de producció

Abans de publicar:

```sh
npm run build
```

El resultat es crea a `dist/`. La carpeta és l’arrel que ha de publicar el servei d’hosting.

No s’ha de publicar directament `src/`, perquè els enllaços i assets s’han de processar mitjançant Parcel.

## Opció Netlify

Configuració recomanada:

- Build command: `npm run build`
- Publish directory: `dist`
- Node: 18 o superior

Si el repositori està en GitHub, Netlify pot executar la compilació automàticament després de cada canvi.

## Opció GitHub Pages

En un repositori amb GitHub Pages:

1. Executar `npm run build`.
2. Publicar el contingut de `dist/` en la branca o la carpeta configurada per Pages.
3. Comprovar els enllaços a `index.html`, `ponents.html`, `article.html` i `concurs.html`.

Les rutes relatives i els assets generats per Parcel permeten una publicació més estable amb `publicUrl: "./"`.

## Checklist abans de publicar

- [ ] `npm run lint:styles` sense errors.
- [ ] `npm run build` finalitza correctament.
- [ ] Les quatre pàgines s’obren des de `dist/`.
- [ ] El menú, l’accordion i el modal funcionen.
- [ ] No hi ha imatges trencades.
- [ ] Les pàgines es veuen bé en mòbil, tauleta i escriptori.
- [ ] El peu i la navegació indiquen les quatre seccions.
