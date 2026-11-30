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

- `$primary`.
- `$secondary`.
- `$success`.
- `$border-radius`.
- `$font-family-sans-serif`.
- `$enable-shadows`.

S’han utilitzat almenys els següents components:

- Navbar.
- Cards.
- Botons.
- Accordion.
- Modal.

Els components s’activen des del JavaScript principal amb `import "bootstrap";`. Això permet el menú col·lapsable, l’acordion i el modal sense JavaScript propi duplicat.

## Font Awesome

Font Awesome Free s’ha incorporat com a dependència externa. S’usa per als icones de navegació i de la pàgina del concurs.

La causa de la tria és una disponibilitat àmplia d’icones coherents i la possibilitat d’usar-ne l’estil CSS com una part més de la identitat visual.

## Imatges

L’article utilitza fotografies remotes de Lorem Picsum temporals com a placeholders visuals. Per a una entrega final sense dependència externa, s’hauria de substituir cada URL per una còpia optimitzada dins `src/assets/images/`, respectant els drets i la mida requerida.
