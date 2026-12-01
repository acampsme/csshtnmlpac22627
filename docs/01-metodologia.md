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

S’ha triat una versió simplificada de SMACSS perquè el projecte és un lloc petit, amb quatre pàgines i elements compartits, i no necessita l’estructura ni el cost de manteniment d’una metodologia més extensa. Aquesta divisió permet aplicar els conceptes estudiats d’organització d’estils i reutilització mantenint una estructura fàcil de seguir i coherent amb un estil de codi directe:

- Variables i configuració global al `_variables.scss`.
- Dependències i personalitzacions de tercers al `_dependencies.scss`.
- Una partial per a cada tipus de pàgina dins `layouts/`.
- Classes descriptives relacionades amb el contingut i no amb una presentació concreta.
- Nesting Sass només quan representa una relació real entre selectors.
- Capes de cascada per separar reset, estructura i components a les pàgines que les necessiten.

Aquest plantejament evita duplicar el peu i la navegació i permet adaptar cada pàgina sense barrejar tots els estils en un sol arxiu.

El procés és incremental: primer s’ha definit el contingut i l’estructura de les quatre pàgines; després, s’han creat els estils comuns i específics; a continuació, s’hi han integrat les dependències i les tècniques requerides; finalment, s’han executat Stylelint i la compilació de producció. Aquesta seqüència permet detectar problemes abans de publicar i revisar cada requisit dins la pàgina on s’aplica.

## Criteris de codi

- HTML semàntic, amb navegació compartida i elements adequats al contingut.
- SCSS separat en parcials, amb variables de disseny i nesting acotat a relacions reals entre elements.
- Noms de classes descriptius en minúscules i separats amb guionets.
- Components Bootstrap quan aporten comportament o estructura reutilitzable; maquetació pròpia quan el requisit demana controlar directament Flex o Grid.
- Estils fluides amb `clamp()`, unitats de viewport modernes i container queries, amb les adaptacions necessàries per a pantalles estretes.
- Validació automatitzada del SCSS amb Stylelint abans de la compilació final.

S’ha partit dels wireframes d’escriptori i s’ha mantingut una composició base orientada a aquesta vista, adaptant després els components a contenidors més estrets. Per tant, l’enfocament és principalment *desktop-first*, no *mobile-first*. Les container queries fan que els canvis responguin a l’espai real de cada component, i no només a l’amplada global de la finestra.
