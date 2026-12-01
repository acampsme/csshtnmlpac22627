# Dependències, Sass i personalitzacions

## Sass

El projecte utilitza Dart Sass mitjançant `@parcel/transformer-sass`. Les característiques obligatòries han estat aplicades:

- Variables: paleta i tipografia a `_variables.scss`.
- Nesting: relacions dins navegació, targetes i articles.
- Funció Sass: `tint()` barreja un color amb blanc.
- Parcials: variables, dependències i una partial per vista.
- Importació: `@use` al fitxer principal i als parcials.

Exemple de funció Sass:

```scss
@function tint($color, $weight: 10%) {
  @return color.mix(white, $color, $weight);
}
```

## Bootstrap 5

Bootstrap 5.3 s’importa amb Sass i es personalitza mitjançant `with (...)` a `_dependencies.scss`.

S’han personalitzat:

- `$primary: variables.$ink` per fer servir el blau fosc de la identitat visual als elements principals.
- `$secondary: variables.$coral` i `$success: variables.$mint` per coordinar estats i accents amb la paleta comuna.
- `$border-radius: 0.75rem` per establir un radi coherent als components.
- `$font-family-sans-serif: variables.$font-family-sans-serif` per compartir la tipografia sans serif del lloc.
- `$enable-shadows: true` per activar les ombres de Bootstrap; els components propis poden definir-ne una de diferent quan el disseny ho requereix.

S’han utilitzat almenys els següents components:

- Navbar.
- Cards.
- Botons.
- Accordion.
- Modal.

Els estils de Bootstrap s’importen des del partial Sass `_dependencies.scss`, amb la configuració anterior, i els components JavaScript s’activen des del fitxer principal amb `import "bootstrap";`. Això proporciona el menú col·lapsable, l’acordió i el modal sense duplicar-ne la lògica.

## Font Awesome

Font Awesome Free s’ha incorporat com a dependència externa. S’usa per als icones de navegació i de la pàgina del concurs.

La causa de la tria és una disponibilitat àmplia d’icones coherents i la possibilitat d’usar-ne l’estil CSS com una part més de la identitat visual.

## Imatges

L’article utilitza fotografies remotes de Lorem Picsum temporals com a placeholders visuals. Per a una entrega final sense dependència externa, s’hauria de substituir cada URL per una còpia optimitzada dins `src/assets/images/`, respectant els drets i la mida requerida.
