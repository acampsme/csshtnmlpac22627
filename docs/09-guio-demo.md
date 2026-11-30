# Guió de la demo — Durada: 5 minuts

## Preparació prèvia

- Obrir `http://localhost:8123` abans de compartir pantalla.
- Tener obertes les quatre pàgines: portada, ponents, article i concurs.
- Preparar una finestra del navegador en mida d’escriptori.
- Tener obert l’IDE amb els fitxers principals per a l’última part.
- Mostrar l’ide de manera breu i evitar navegar entre arxius sense un objectiu.
- Provar abans el desplegable de navegació, l’acordion i el modal.

## 0:00–0:30 — Presentació i objectiu

**Acció:** Mostrar la portada i mantenir-se a la pàgina principal.

**Text suggerit:**

> «Hola, em dic [Àlex]. Aquesta demo presenta el projecte “Veus obertes”, un lloc responsive per a unes jornades literàries i un concurs. S’han desenvolupat quatre pàgines amb HTML, Sass i Bootstrap dins l’UOC Boilerplate.»

**Punt a destacar:**

- El projecte té una identitat literària i contemporània.
- La paleta freda és comuna a les quatre pàgines.
- Les pàgines formen un conjunt visual coherent.

## 0:30–1:20 — Portada i disseny responsive

**Acció:** Repassar la composició de la portada i reduir progressivament la finestra.

**Text suggerit:**

> «La portada està presentada com un pòster promocional. CSS Grid distribueix el titular, la data, el text i el selló del concurs. La navegació i el peu mantenen la mateixa identitat visual.»

**Punts a destacar:**

- L’organització és tipus cartell i no una pàgina tradicional.
- La portada usa CSS Grid.
- Existeix una versió alternativa amb Flex quan el navegador no admet Grid.
- Les columnes i tipus fluid adaptan el disseny a pantalles més estretes.

**Text opcional sobre `@supports`:**

> «La versió alternativa està dins `@supports not (display: grid)`. Aquest bloc assegura una maquetació funcional en navegadors que no suportin CSS Grid.»

## 1:20–2:10 — Pàgina de ponents

**Acció:** Obrir `ponents.html` i mostrar les targetes. Reduir la finestra per veure els canvis.

**Text suggerit:**

> «Aquesta pàgina presenta els ponents i tallers. La retícula s’ha construït exclusivament amb Flex, sense utilitzar les classes `.row` o `.col-*` de Bootstrap.»

**Punts a destacar:**

- Hi ha sis targetes de ponent.
- S’utilitza `display: flex` i `flex-wrap`.
- Una retícula ampla mostra tres targetes per fila.
- Els contenidors mitjans passen a dues targetes.
- Els contenidors estrets passen a una sola targeta.
- Les container queries ajusten la retícula segons l’espai real disponible.

**Text opcional:**

> «La decisió és que les targetes ocupin més espai quan el contenidor es redueix, i no que segueixin una columna fixa.»

## 2:10–3:10 — Pàgina de l’article

**Acció:** Obrir `article.html`. Repassar titular, paràgrafs, imatges, cita i llista.

**Text suggerit:**

> «La pàgina següent segueix el format d’un article editorial. Inclou més de quatre paràgrafs, dues fotografies, una cita i una llista numerada que resumeix els tres dies de les jornades.»

**Punts a destacar:**

- El `<blockquote>` té un format diferent del text normal.
- La llista té un format propi i no una numeració visual estàndard.
- `:has()` detecta la introducció principal i ajusta el seu estil.
- `:is()` agrupa regles de títols i elements relacionats.
- La pàgina usa capes de cascada per separar reset, layout i components.
- Les container queries ajusten l’amplada i els tipus de l’article.

**Text opcional sobre `:has()`:**

> «He utilitzat `:has(.lead)` perquè l’estil depèn de l’existència real de la introducció dins el cos de l’article.»

**Text opcional sobre les capes:**

> «Les capes eviten haver d’augmentar arbitràriament l’especificitat: els components tenen precedència sobre el layout i el reset.»

## 3:10–4:00 — Pàgina del concurs

**Acció:** Obrir `concurs.html`.

**Text suggerit:**

> «La pàgina lliure correspon al concurs literari. Presenta categories, dates i premis i integra components interactius de Bootstrap.»

**Demostració:**

1. Obrir l’acordion de categories.
2. Mostrar les altres seccions.
3. Obrir el modal amb el botó **Veure bases**.
4. Tancar el modal amb **Entesos** o el botó de tancament.

**Punts a destacar:**

- S’utilitza l’acordion per organitzar informació compacta.
- El modal presenta les bases sense abandonar la pàgina.
- Aquesta pàgina té una paleta i un motiu comuns amb la resta del lloc.
- S’utilitzen unitats modernes: `dvh`, `cqi` i `clamp()`.
- També s’utilitza `oklch()` com a format de color en la pàgina lliure.

**Text opcional:**

> «Aquesta pàgina compleix el contingut lliure sense perdre coherència amb la identitat gràfica del projecte.»

## 4:00–4:40 — Sass, dependències i qualitat

**Acció:** Mostrar breument els fitxers següents:

- `_variables.scss`.
- `_dependencies.scss`.
- Una partial de layout.
- `.stylelintrc.json`.
- `.sassrc.json`.

**Text suggerit:**

> «Els estils comparteixen variables i parcials Sass. Bootstrap està personalitzat amb els colors, el radi i les ombres de la pàgina. També he incorporat Font Awesome per a les icones i Stylelint per validar el codi.»

**Punts a destacar:**

- S’utilitzen variables i imbricació.
- Existeixen funcions i parcials Sass.
- `_dependencies.scss` importa i personalitza Bootstrap.
- El projecte usa almenys cinc components Bootstrap o famílies de components.
- Font Awesome és la dependència externa visible.
- `.stylelintrc.json` aplica les normes de qualitat.

**Acció opcional de terminal:**

Executar sense interrompre la demo:

```sh
npm run lint:styles
npm run build
```

**Text associat:**

> «La validació final confirma que Stylelint no detecta errors i que Parcel genera correctament el lloc publicable a `dist/`.»

## 4:40–5:00 — Tancament

**Text suggerit:**

> «En resum, el projecte combina una arquitectura Sass reutilitzable, una identitat visual comuna i tècniques CSS modernes. S’han aplicat Grid i Flex, container queries, pseudoclasses funcionals, capes de cascada i components Bootstrap personalitzats. Gràcies per la vostra atenció. Quedem oberts a preguntes.»

## Checklist immediata abans de gravar

- [ ] La pàgina de portada està carregada abans de començar.
- [ ] El port 8123 està disponible.
- [ ] No queden processos Parcel duplicats.
- [ ] El desplegable responsive funciona.
- [ ] Les tres seccions de l’acordion poden obrir-se.
- [ ] El modal pot obrir-se i tancar-se.
- [ ] Les fotografies remotes carreguen o tenen un substitut local preparat.
- [ ] Les eines de l’IDE no mostren arxius irrelevants.
- [ ] El terminal està disponible per a les ordres de validació.
- [ ] La gravació és estable i es pot passar a pantalla completa.

## Referències ràpides per compartir pantalla

- Portada: `src/index.html`.
- Ponents: `src/ponents.html`.
- Article: `src/article.html`.
- Concurs: `src/concurs.html`.
- Variables: `src/assets/styles/_variables.scss`.
- Bootstrap: `src/assets/styles/_dependencies.scss`.
- Stylelint: `.stylelintrc.json`.
- README: `README.md`.
