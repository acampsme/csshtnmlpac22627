# Procés de desenvolupament i validació

## Requisits i obtenció del projecte

El projecte parteix del [UOC Boilerplate](https://github.com/uoc-advanced-html-css/uoc-boilerplate), basat en Parcel 2. Cal tenir instal·lat Node.js 18 o superior i npm. El repositori del projecte és [acampsme/csshtnmlpac22627](https://github.com/acampsme/csshtnmlpac22627).

Per clonar-lo en una màquina nova:

```sh
git clone https://github.com/acampsme/csshtnmlpac22627.git
cd csshtnmlpac22627
```

El repositori inclou `package-lock.json`; per instal·lar les versions bloquejades en una instal·lació neta:

```sh
npm ci
```

En una instal·lació on es vulgui actualitzar o regenerar el lockfile, es pot fer servir `npm install`. Les dependències inclouen Parcel i el transformador Sass, Bootstrap, Font Awesome, Stylelint, la configuració SCSS i els plugins corresponents.

## Entorn de desenvolupament

Des de la carpeta arrel:

```sh
npm run dev
```

L’script neteja els directoris de compilació i caché i inicia el servidor de desenvolupament de Parcel al port 8123, amb recàrrega en canviar els fitxers d’entrada. El contingut editable del lloc és a `src/`; no s’han d’editar manualment els fitxers generats de `dist/`.

## Validació de qualitat i compilació

Abans de generar els fitxers publicables, s’executen Stylelint i la compilació de producció:

```sh
npm run lint:styles
npm run build
```

`npm run lint:styles` valida tots els SCSS de `src/` segons `.stylelintrc.json`. `npm run build` neteja els resultats anteriors i demana a Parcel que compili i optimitzi HTML, CSS, JavaScript i recursos dins `dist/`.

També hi ha un script `npm test`, però actualment només imprimeix el missatge informatiu del boilerplate: no és una suite de proves automatitzades. Per això, la validació efectiva d’aquesta pràctica es basa en Stylelint, la compilació i la comprovació manual de les pàgines i dels seus comportaments.

## Resultats de validació

- Stylelint no informa d’errors als fitxers SCSS.
- La compilació de producció de Parcel finalitza i genera `dist/`.
- S’hi verifiquen les quatre pàgines: `index.html`, `ponents.html`, `article.html` i `concurs.html`.
- En aquesta validació, Parcel també va imprimir un missatge de shell sobre la ruta local amb espais (`/bin/sh: /Users/alexcamps/Desktop/uoc/Assignatures: No such file or directory`), però la comanda va retornar codi 0 i va generar les quatre pàgines i els assets de producció.

## Notes tècniques

### Ruta de treball amb espais

La carpeta de treball local conté espais. Cal executar les comandes des de l’arrel del repositori i evitar passar rutes no entrecomillades a scripts o eines de línia d’ordres. El missatge de shell esmentat anteriorment no ha impedit la compilació, però s’ha de tornar a comprovar si reapareix en un altre entorn o impedeix el desplegament.

### Caché de Parcel

No s’ha de barrejar una neteja o compilació de producció amb un servidor de desenvolupament actiu. Si cal una compilació neta, primer s’atura el servidor i després s’executa:

```sh
npm run build
```

`npm run build` ja comença netejant els resultats anteriors; normalment no cal executar `npm run clean` abans.
