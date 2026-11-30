# Metodologia i arquitectura

## Objectiu

El projecte és un lloc responsive de quatre pàgines per a les jornades literàries «Veus obertes» i el seu concurs. La seva estructura combina un plantejament editorial, components web reutilitzables i tècniques CSS modernes.

## Workflow frontend

S’ha partit del UOC Boilerplate, que proporciona Parcel, Sass i minificació per a la compilació final. El desenvolupament segueix un cicle incremental:

1. Instal·lació i configuració del boilerplate.
2. Definició de la identitat, pàgines i estructura HTML.
3. Creació de variables, parcials i estils per pàgina.
4. Integració de Bootstrap i Font Awesome.
5. Validació de Sass i HTML mitjançant les eines del projecte.
6. Compilació de producció i verificació dels quatre documents.

L’ordre dels fitxers és:

- `src/index.html`: portada.
- `src/ponents.html`: ponents.
- `src/article.html`: article.
- `src/concurs.html`: concurs.
- `src/views/header.html`: navegació comuna.
- `src/views/footer.html`: peu comú.
- `src/assets/styles/`: variables, dependències i estils.
- `src/assets/scripts/main.js`: càrrega de JavaScript i components.

## Metodologia d’estil

S’ha aplicat una versió simplificada de SMACSS:

- Variables i configuració global al `_variables.scss`.
- Dependències i personalitzacions de tercers al `_dependencies.scss`.
- Una partial per a cada tipus de pàgina dins `layouts/`.
- Classes descriptives relacionades amb el contingut i no amb una presentació concreta.
- Nesting Sass només quan representa una relació real entre selectors.
- Capes de cascada per separar reset, estructura i components a les pàgines que les necessiten.

Aquest plantejament evita duplicar el peu i la navegació i permet adaptar cada pàgina sense barrejar tots els estils en un sol arxiu.
