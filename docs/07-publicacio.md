# Publicació i desplegament

## Enllaços del projecte i estat

- Repositori GitHub: [https://github.com/acampsme/csshtnmlpac22627](https://github.com/acampsme/csshtnmlpac22627).
- URL pública de Netlify: [https://uoccsshtml2.netlify.app/](https://uoccsshtml2.netlify.app/).

## Compilació de producció

Abans de publicar:

```sh
npm run build
```

El resultat es crea a `dist/`. La carpeta és l’arrel que ha de publicar el servei d’hosting.

No s’ha de publicar directament `src/`, perquè els enllaços i assets s’han de processar mitjançant Parcel.

## Configuració de Netlify

El lloc ja està publicat a l’URL anterior. Per reproduir la configuració o desplegar actualitzacions:

1. Crear un lloc nou a Netlify i connectar el repositori GitHub `acampsme/csshtnmlpac22627`.
2. Configurar la comanda de build com `npm run build` i el directori publicat com `dist`.
3. Seleccionar Node.js 18 o superior i iniciar el desplegament.
4. Revisar els logs per confirmar que la instal·lació i la compilació acaben correctament.
5. Obrir les quatre pàgines a [uoccsshtml2.netlify.app](https://uoccsshtml2.netlify.app/), provar la navegació i els components interactius, i revisar les vistes mòbil i escriptori.

Amb el repositori connectat, Netlify pot tornar a compilar i publicar automàticament cada canvi integrat a la branca configurada.

## Alternativa: GitHub Pages

Si en lloc de Netlify es tria GitHub Pages:

1. Executar `npm run build`.
2. Publicar el contingut de `dist/` en la branca o la carpeta configurada per Pages.
3. Comprovar els enllaços a `index.html`, `ponents.html`, `article.html` i `concurs.html`.

Les rutes relatives i els assets generats per Parcel permeten una publicació més estable amb `publicUrl: "./"`.

## Checklist abans de publicar

- [ ] `npm run lint:styles` sense errors.
- [ ] `npm run build` finalitza correctament.
- [ ] Les quatre pàgines s’obren des de `dist/`.
- [ ] El menú, l’acordió i el modal funcionen.
- [ ] No hi ha imatges trencades.
- [ ] Les pàgines es veuen bé en mòbil, tauleta i escriptori.
- [ ] El peu i la navegació indiquen les quatre seccions.
- [x] S’ha afegit a la documentació l’URL pública real de Netlify.
