# Comprovació dels requisits PAC2

## Requisits generals

| Requisit | Implementació |
| --- | --- |
| UOC Boilerplate i Parcel | Build i servidor basats en el boilerplate |
| Sass | Variables, nesting, funció, parcials i `@use` |
| Stylelint | Configuració pròpia i ordre npm |
| Bootstrap 5 Sass | Personalització i cinc famílies de components |
| Flex | Retícula de ponents sense grid propietari |
| Grid i fallback | Portada amb Grid i `@supports not` |
| Pàgina article | Article amb quatre paràgrafs i dues fotografies |
| Pseudoclasses | `:has()` i `:is()` |
| Pàgina lliure | Bases i premis del concurs |
| Container queries | Una consulta o més a les quatre pàgines |
| Capes de cascada | Portada i article |
| Dependència externa | Font Awesome |
| Design responsiveness | Estructura flexible i contenidors adaptatius |

## Components Bootstrap utilitzats

- Navbar.
- Cards.
- Botons.
- Accordion.
- Modal.

## Pàgines i requeriments

### Portada

CSS Grid, composició tipus pòster i fallback amb Flex dins `@supports not`.

### Ponents

Retícula `flex-wrap`, sense `.row` ni `.col-*`, amb tres, dues i una columna segons el contenidor.

### Article

Mínim quatre paràgrafs, dues fotografies, `<blockquote>`, llista i pseudoclasses funcionals.

### Concurs

Contingut lliure, colors i unitats modernes, component accordion i modal.

## Metodologia i qualitat

S’ha documentat la metodologia SMACSS simplificada, la selecció de colors, la personalització Bootstrap, les incidències i les passes de validació.
