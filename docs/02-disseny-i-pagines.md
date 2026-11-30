# Decisions de disseny i pàgines

## Identitat visual

El lloc utilitza una identitat literària i contemporània basada en:

- Blau fosc `#12304a` per a text i estructura.
- Blau glacial i lavanda per a superfícies i accents.
- Línies marcades i ombres sòlides inspirades en cartelleria.
- Un motiu geomètric diagonal repetit sobre una quadrícula suau de 3rem.
- Tipografia serif per als titulars i sans-serif per als textos i controls.

Aquesta paleta és comuna a les quatre pàgines. Els formats canvien, però les línies, ombres i colors mantenen la mateixa família visual.

## Portada

La portada se representa com un pòster promocional. El titular ocupa una composició central i inclou la data, la frase institucional i un selló que anuncia el concurs.

Tècnicament, és una composició CSS Grid amb una alternativa Flex per als navegadors que no admeten Grid. També conté una consulta de contenidor perquè la composició canviï quan l’espai disponible és inferior a 650 píxel.

## Pàgina de ponents

La pàgina de ponents presenta sis personatges mitjançant una retícula Flex pròpia. No s’utilitzen les classes `.row` ni `.col-*` de Bootstrap.

La retícula canvia:

- Tres targetes per fila en contenidors amplis.
- Dues targetes per fila en contenidors mitjans.
- Una targeta per fila en contenidors estrets.

## Pàgina de l’article

L’article presenta les jornades i inclou:

- Quatre paràgrafs o més.
- Dos elements `<figure>` amb fotografia i peu.
- Una cita `<blockquote>`.
- Una llista ordenada estilitzada.
- Element `lead` detectat amb `:has()`.
- Agrupació funcional amb `:is()`.

## Pàgina del concurs

La pàgina lliure presenta les bases i premis. Usa components Bootstrap accessibles: accordion i modal. Un comptador visual i un hero editorial mantenen el mateix motiu que la resta del lloc.
