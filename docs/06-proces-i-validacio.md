# Procés de desenvolupament i validació

## Instal·lació

Des de l’arrel del projecte:

```sh
npm install
```

## Desenvolupament

```sh
npm run dev
```

La comanda executa la neteja i arrenca Parcel al port 8123 amb recàrrega.

## Validació

S’han executat:

```sh
npm run lint:styles
npm run build
npm run test
```

Els resultats esperats són:

- Stylelint sense diagnostics.
- Parcel genera `dist/`.
- La comanda test retorna el missatge de verificació.
- Les pàgines `index.html`, `ponents.html`, `article.html` i `concurs.html` existeixen al directori de producció.

## Problemes resolts

### Espai amb dos punts al path

Les comandes poden mostrar un camí trencat quan el directori conté dos punts. En aquests casos cal mantenir la ruta del projecte sense `:` segons indica el README original de UOC Boilerplate o executar el projecte des d’una ruta sense aquest caràcter.

### Caché de Parcel

Durant les proves s’ha detectat que executar neteges mentre Parcel estava actiu podia deixar referències de caché obsoletes. La solució és no barrejar `npm run clean` o `npm run build` amb una instància dev activa.

Per recuperar un estat net:

```sh
npm run clean
npm run parcel:serve
```

Només ha de romandre una instància escoltant al port 8123.

### Avisos Sass de Bootstrap

Bootstrap usa algunes funcions internes que Sass considera obsoletes. La configuració de `.sassrc.json` silencia aquestes deprecacions conegudes i els avisos de les dependències sense alterar el resultat CSS.

### Compilació Bootstrap

L’error inicial era causat per una sintaxi anticipada del partial principal i de les opcions `@use`. S’ha corregit amb `_dependencies.scss` i el bloc `@use "bootstrap/scss/bootstrap" with (...)`.

## Comprovació HTTP

Les quatre pàgines s’han comprovat amb `curl -I` i han retornat `200 OK`:

- `/index.html`
- `/ponents.html`
- `/article.html`
- `/concurs.html`
