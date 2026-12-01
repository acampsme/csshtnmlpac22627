# VEUS OBERTES

## Memòria i documentació integral del projecte

**PAC2 · Eines HTML i CSS II**  
**Lloc web responsive per a unes jornades literàries i un concurs**

**Repositori:** [acampsme/csshtnmlpac22627](https://github.com/acampsme/csshtnmlpac22627)  
**Lloc publicat:** [https://uoccsshtml2.netlify.app/](https://uoccsshtml2.netlify.app/)

---

## Índex

1. [Metodologia i arquitectura](#1-metodologia-i-arquitectura)
2. [Decisions de disseny i pàgines](#2-decisions-de-disseny-i-pagines)
3. [Tècniques CSS i requisits tècnics](#3-tecniques-css-i-requisits-tecnics)
4. [Dependències, Sass i personalitzacions](#4-dependencies-sass-i-personalitzacions)
5. [Stylelint i qualitat del codi](#5-stylelint-i-qualitat-del-codi)
6. [Procés de desenvolupament i validació](#6-proces-de-desenvolupament-i-validacio)
7. [Publicació i desplegament](#7-publicacio-i-desplegament)
8. [Comprovació dels requisits PAC2](#8-comprovacio-dels-requisits-pac2)
9. [Guió de la demo de cinc minuts](#9-guio-de-la-demo-de-cinc-minuts)

---

## 1. Metodologia i arquitectura

### Objectiu

El projecte és un lloc responsive de quatre pàgines per a les jornades literàries «Veus obertes» i el seu concurs. La seva estructura combina un plantejament editorial, components web reutilitzables i tècniques CSS modernes.

### Workflow frontend

S’ha partit del UOC Boilerplate, que proporciona Parcel, Sass i minificació per a la compilació final. El desenvolupament segueix un cicle incremental:

1. Instal·lació i configuració del boilerplate.
2. Definició de la identitat, les pàgines i l’estructura HTML.
3. Creació de variables, parcials i estils per pàgina.
4. Integració de Bootstrap i Font Awesome.
5. Validació del Sass i l’HTML mitjançant les eines del projecte.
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

### Metodologia d’estil

S’ha triat una versió simplificada de SMACSS perquè el projecte és un lloc petit, amb quatre pàgines i elements compartits, i no necessita l’estructura ni el cost de manteniment d’una metodologia més extensa. Aquesta divisió permet aplicar els conceptes estudiats d’organització d’estils i reutilització mantenint una estructura fàcil de seguir i coherent amb un estil de codi directe:

- Variables i configuració global al `_variables.scss`.
- Dependències i personalitzacions de tercers al `_dependencies.scss`.
- Una partial per a cada tipus de pàgina dins `layouts/`.
- Classes descriptives relacionades amb el contingut i no amb una presentació concreta.
- Nesting Sass només quan representa una relació real entre selectors.
- Capes de cascada per separar reset, estructura i components a les pàgines que les necessiten.

Aquest plantejament evita duplicar el peu i la navegació i permet adaptar cada pàgina sense barrejar tots els estils en un sol arxiu.

El procés és incremental: primer s’ha definit el contingut i l’estructura de les quatre pàgines; després, s’han creat els estils comuns i específics; a continuació, s’hi han integrat les dependències i les tècniques requerides; finalment, s’han executat Stylelint i la compilació de producció. Aquesta seqüència permet detectar problemes abans de publicar i revisar cada requisit dins la pàgina on s’aplica.

### Criteris de codi

- HTML semàntic, amb navegació compartida i elements adequats al contingut.
- SCSS separat en parcials, amb variables de disseny i nesting acotat a relacions reals entre elements.
- Noms de classes descriptius en minúscules i separats amb guionets.
- Components Bootstrap quan aporten comportament o estructura reutilitzable; maquetació pròpia quan el requisit demana controlar directament Flex o Grid.
- Estils fluids amb `clamp()`, unitats de viewport modernes i container queries, amb les adaptacions necessàries per a pantalles estretes.
- Validació automatitzada del SCSS amb Stylelint abans de la compilació final.

S’ha partit dels wireframes d’escriptori i s’ha mantingut una composició base orientada a aquesta vista, adaptant després els components a contenidors més estrets. Per tant, l’enfocament és principalment *desktop-first*, no *mobile-first*. Les container queries fan que els canvis responguin a l’espai real de cada component, i no només a l’amplada global de la finestra.

## 2. Decisions de disseny i pàgines

### Identitat visual

El lloc utilitza una identitat literària i contemporània basada en:

- Blau fosc `#12304a` per a text i estructura.
- Blau glacial i lavanda per a superfícies i accents.
- Línies marcades i ombres sòlides inspirades en cartelleria.
- Un motiu geomètric diagonal repetit sobre una quadrícula suau de 3rem.
- Tipografia serif per als titulars i sans-serif per als textos i controls.

Aquesta paleta és comuna a les quatre pàgines. Els formats canvien, però les línies, ombres i colors mantenen la mateixa família visual.

### Portada

La portada es representa com un pòster promocional. El titular ocupa una composició central i inclou la data, la frase institucional i un segell que anuncia el concurs.

Tècnicament, és una composició CSS Grid amb una alternativa Flex per als navegadors que no admeten Grid. També conté una consulta de contenidor perquè la composició canviï quan l’espai disponible és inferior a 650 píxels.

### Pàgina de ponents

La pàgina de ponents presenta sis persones mitjançant una retícula Flex pròpia. No s’utilitzen les classes `.row` ni `.col-*` de Bootstrap.

La retícula canvia:

- Tres targetes per fila en contenidors amplis.
- Dues targetes per fila en contenidors mitjans.
- Una targeta per fila en contenidors estrets.

### Pàgina de l’article

L’article presenta les jornades i inclou:

- Quatre paràgrafs o més.
- Dos elements `<figure>` amb fotografia i peu.
- Una cita `<blockquote>`.
- Una llista ordenada estilitzada.
- Un element `lead` detectat amb `:has()`.
- Una agrupació funcional amb `:is()`.

### Pàgina del concurs

La pàgina lliure presenta les bases i els premis. Utilitza components Bootstrap accessibles: accordion i modal. Un comptador visual i un hero editorial mantenen el mateix motiu que la resta del lloc.

## 3. Tècniques CSS i requisits tècnics

### CSS Grid i fallback

La portada utilitza `display: grid` a `.poster`. El bloc `@supports (display: grid)` confirma i activa la composició Grid.

També existeix `@supports not (display: grid)` amb una composició alternativa basada en Flex:

```scss
@supports not (display: grid) {
  .poster {
    display: flex;
    flex-direction: column;
  }
}
```

### Flexbox

La pàgina de ponents utilitza:

- `display: flex`.
- `flex-wrap: wrap`.
- Amplades calculades amb `calc(...)`.
- Un espaiat coherent entre targetes.

No s’utilitzen utilitats Bootstrap `.row` ni `.col-*` per a aquesta retícula.

### Container queries

Cada pàgina defineix un context de contenidor:

- Portada: `container: poster / inline-size`.
- Ponents: `container: speakers / inline-size`.
- Article: `container: article / inline-size`.
- Concurs: `container: contest / inline-size`.

Les queries actuen sobre l’espai real del contenidor i no només sobre la mida global de la finestra. Això permet adaptar una retícula sense dependència directa del dispositiu.

Exemple a la pàgina de ponents:

```scss
@container speakers (max-width: 800px) {
  .speaker-card {
    width: calc(50% - 0.625rem);
  }
}
```

### Pseudoclasses funcionals

A la pàgina de l’article:

- `:has(.lead)` detecta quan el cos conté la introducció principal i personalitza el text.
- `:is(h2, h3)` agrupa l’estil dels títols secundaris i evita duplicar regles.

Les pseudoclasses tenen una finalitat: detectar estructura i agrupar seleccions relacionades, no substituir incorrectament classes semàntiques.

### Capes de cascada

La portada i l’article defineixen `@layer reset, layout, components`. Això estableix la prioritat de cascada:

1. `reset`.
2. `layout`.
3. `components`.

Els components poden sobrescriure les regles de layout sense augmentar arbitràriament l’especificitat.

### Noves unitats i colors

La pàgina lliure combina:

- `dvh` per a altures dependents de la finestra visible.
- `cqi` i `cqw` per a tipografies i dimensions basades en el contenidor.
- `clamp()` per a valors fluidament escalables.
- `oklch()` per a un fons de color perceptualment coherent.

### Bootstrap responsive

Es conserva la navegació col·lapsable de Bootstrap i els components interactius. Els estils propis personalitzen la mateixa estructura sense eliminar la semàntica ni l’accés per teclat dels components.

## 4. Dependències, Sass i personalitzacions

### Sass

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

### Bootstrap 5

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

### Font Awesome

Font Awesome Free s’ha incorporat com a dependència externa. S’utilitza per a les icones de navegació i de la pàgina del concurs.

La causa de la tria és una disponibilitat àmplia d’icones coherents i la possibilitat d’usar-ne l’estil CSS com una part més de la identitat visual.

### Imatges

L’article utilitza fotografies remotes de Lorem Picsum temporals com a placeholders visuals. Per a una entrega final sense dependència externa, s’hauria de substituir cada URL per una còpia optimitzada dins `src/assets/images/`, respectant els drets i la mida requerida.

## 5. Stylelint i qualitat del codi

### Configuració

El projecte incorpora:

- `stylelint`.
- `stylelint-config-standard-scss`.
- `stylelint-scss`.

La configuració es troba a `.stylelintrc.json`.

Normes principals:

- Patró dels noms de variables Sass.
- Patró dels noms de classes.
- Notació moderna de les funcions de color.
- Bloqueig de propietats longhand redundants.
- Compatibilitat amb les sentències SCSS.

### Ordre de validació

Executar:

```sh
npm run lint:styles
```

El resultat ha de ser sense errors. També es pot corregir notació automàticament:

```sh
npx stylelint --fix "src/**/*.scss"
```

### Deprecacions Sass

El fitxer `.sassrc.json` configura Parcel perquè silenciï deprecacions ja conegudes que provenen de dependències externes i que no sorgeixen del SCSS propi.

Es manté `quietDeps: true` i una llista limitada de categories obsoletes. Això evita reduir el nivell de qualitat dels avisos que sí afecten arxius propis.

### Criteris generals

- HTML semàntic amb idioma i etiquetes adequades.
- Navegació reutilitzada mitjançant parcials PostHTML.
- Text alternatiu a les imatges.
- Botons i enllaços amb noms comprensibles.
- Responsiveness comprovada mitjançant una estructura fluida i container queries.
- Validació de producció abans de publicar.

## 6. Procés de desenvolupament i validació

### Requisits i obtenció del projecte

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

### Entorn de desenvolupament

Des de la carpeta arrel:

```sh
npm run dev
```

L’script neteja els directoris de compilació i caché i inicia el servidor de desenvolupament de Parcel al port 8123, amb recàrrega en canviar els fitxers d’entrada. El contingut editable del lloc és a `src/`; no s’han d’editar manualment els fitxers generats de `dist/`.

### Validació de qualitat i compilació

Abans de generar els fitxers publicables, s’executen Stylelint i la compilació de producció:

```sh
npm run lint:styles
npm run build
```

`npm run lint:styles` valida tots els SCSS de `src/` segons `.stylelintrc.json`. `npm run build` neteja els resultats anteriors i demana a Parcel que compili i optimitzi HTML, CSS, JavaScript i recursos dins `dist/`.

També hi ha un script `npm test`, però actualment només imprimeix el missatge informatiu del boilerplate: no és una suite de proves automatitzades. Per això, la validació efectiva d’aquesta pràctica es basa en Stylelint, la compilació i la comprovació manual de les pàgines i dels seus comportaments.

### Resultats de validació

- Stylelint no informa d’errors als fitxers SCSS.
- La compilació de producció de Parcel finalitza i genera `dist/`.
- S’hi verifiquen les quatre pàgines: `index.html`, `ponents.html`, `article.html` i `concurs.html`.
- En aquesta validació, Parcel també va imprimir un missatge de shell sobre la ruta local amb espais (`/bin/sh: /Users/alexcamps/Desktop/uoc/Assignatures: No such file or directory`), però la comanda va retornar codi 0 i va generar les quatre pàgines i els assets de producció.

### Notes tècniques

#### Ruta de treball amb espais

La carpeta de treball local conté espais. Cal executar les comandes des de l’arrel del repositori i evitar passar rutes no entrecomillades a scripts o eines de línia d’ordres. El missatge de shell esmentat anteriorment no ha impedit la compilació, però s’ha de tornar a comprovar si reapareix en un altre entorn o impedeix el desplegament.

#### Caché de Parcel

No s’ha de barrejar una neteja o compilació de producció amb un servidor de desenvolupament actiu. Si cal una compilació neta, primer s’atura el servidor i després s’executa:

```sh
npm run build
```

`npm run build` ja comença netejant els resultats anteriors; normalment no cal executar `npm run clean` abans.

## 7. Publicació i desplegament

### Enllaços del projecte i estat

- Repositori GitHub: [https://github.com/acampsme/csshtnmlpac22627](https://github.com/acampsme/csshtnmlpac22627).
- URL pública de Netlify: [https://uoccsshtml2.netlify.app/](https://uoccsshtml2.netlify.app/).

### Compilació de producció

Abans de publicar:

```sh
npm run build
```

El resultat es crea a `dist/`. La carpeta és l’arrel que ha de publicar el servei d’hosting.

No s’ha de publicar directament `src/`, perquè els enllaços i assets s’han de processar mitjançant Parcel.

### Configuració de Netlify

El lloc ja està publicat a l’URL anterior. Per reproduir la configuració o desplegar actualitzacions:

1. Crear un lloc nou a Netlify i connectar el repositori GitHub `acampsme/csshtnmlpac22627`.
2. Configurar la comanda de build com `npm run build` i el directori publicat com `dist`.
3. Seleccionar Node.js 18 o superior i iniciar el desplegament.
4. Revisar els logs per confirmar que la instal·lació i la compilació acaben correctament.
5. Obrir les quatre pàgines a [uoccsshtml2.netlify.app](https://uoccsshtml2.netlify.app/), provar la navegació i els components interactius, i revisar les vistes mòbil i escriptori.

Amb el repositori connectat, Netlify pot tornar a compilar i publicar automàticament cada canvi integrat a la branca configurada.

### Alternativa: GitHub Pages

Si en lloc de Netlify es tria GitHub Pages:

1. Executar `npm run build`.
2. Publicar el contingut de `dist/` en la branca o la carpeta configurada per Pages.
3. Comprovar els enllaços a `index.html`, `ponents.html`, `article.html` i `concurs.html`.

Les rutes relatives i els assets generats per Parcel permeten una publicació més estable amb `publicUrl: "./"`.

### Checklist abans de publicar

- [ ] `npm run lint:styles` sense errors.
- [ ] `npm run build` finalitza correctament.
- [ ] Les quatre pàgines s’obren des de `dist/`.
- [ ] El menú, l’acordió i el modal funcionen.
- [ ] No hi ha imatges trencades.
- [ ] Les pàgines es veuen bé en mòbil, tauleta i escriptori.
- [ ] El peu i la navegació indiquen les quatre seccions.
- [x] S’ha afegit a la documentació l’URL pública real de Netlify.

## 8. Comprovació dels requisits PAC2

### Requisits generals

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
| Disseny responsive | Estructura flexible i contenidors adaptatius |

### Components Bootstrap utilitzats

- Navbar.
- Cards.
- Botons.
- Accordion.
- Modal.

### Pàgines i requeriments

#### Portada

CSS Grid, composició tipus pòster i fallback amb Flex dins `@supports not`.

#### Ponents

Retícula `flex-wrap`, sense `.row` ni `.col-*`, amb tres, dues i una columna segons el contenidor.

#### Article

Mínim quatre paràgrafs, dues fotografies, `<blockquote>`, llista i pseudoclasses funcionals.

#### Concurs

Contingut lliure, colors i unitats modernes, component accordion i modal.

### Metodologia i qualitat

S’ha documentat la metodologia SMACSS simplificada, la selecció de colors, la personalització Bootstrap, les incidències i les passes de validació.

## 9. Guió de la demo de cinc minuts

### Preparació prèvia

- Obrir `http://localhost:8123` abans de compartir pantalla.
- Tenir obertes les quatre pàgines: portada, ponents, article i concurs.
- Preparar una finestra del navegador en mida d’escriptori.
- Tenir obert l’IDE amb els fitxers principals per a l’última part.
- Mostrar l’IDE de manera breu i evitar navegar entre arxius sense un objectiu.
- Provar abans el desplegable de navegació, l’acordió i el modal.

### 0:00–0:30 — Presentació i objectiu

**Acció:** Mostrar la portada i mantenir-se a la pàgina principal.

**Text suggerit:**

> «Hola, em dic [Àlex]. Aquesta demo presenta el projecte “Veus obertes”, un lloc responsive per a unes jornades literàries i un concurs. S’han desenvolupat quatre pàgines amb HTML, Sass i Bootstrap dins l’UOC Boilerplate.»

**Punts a destacar:**

- El projecte té una identitat literària i contemporània.
- La paleta freda és comuna a les quatre pàgines.
- Les pàgines formen un conjunt visual coherent.

### 0:30–1:20 — Portada i disseny responsive

**Acció:** Repassar la composició de la portada i reduir progressivament la finestra.

**Text suggerit:**

> «La portada està presentada com un pòster promocional. CSS Grid distribueix el titular, la data, el text i el segell del concurs. La navegació i el peu mantenen la mateixa identitat visual.»

**Punts a destacar:**

- L’organització és tipus cartell i no una pàgina tradicional.
- La portada usa CSS Grid.
- Existeix una versió alternativa amb Flex quan el navegador no admet Grid.
- Les columnes i la tipografia fluides adapten el disseny a pantalles més estretes.

**Text opcional sobre `@supports`:**

> «La versió alternativa està dins `@supports not (display: grid)`. Aquest bloc assegura una maquetació funcional en navegadors que no suportin CSS Grid.»

### 1:20–2:10 — Pàgina de ponents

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

### 2:10–3:10 — Pàgina de l’article

**Acció:** Obrir `article.html`. Repassar titular, paràgrafs, imatges, cita i llista.

**Text suggerit:**

> «La pàgina següent segueix el format d’un article editorial. Inclou més de quatre paràgrafs, dues fotografies, una cita i una llista numerada que resumeix els tres dies de les jornades.»

**Punts a destacar:**

- El `<blockquote>` té un format diferent del text normal.
- La llista té un format propi i no una numeració visual estàndard.
- `:has()` detecta la introducció principal i ajusta el seu estil.
- `:is()` agrupa regles de títols i elements relacionats.
- La pàgina usa capes de cascada per separar reset, layout i components.
- Les container queries ajusten l’amplada i la tipografia de l’article.

**Text opcional sobre `:has()`:**

> «He utilitzat `:has(.lead)` perquè l’estil depèn de l’existència real de la introducció dins el cos de l’article.»

**Text opcional sobre les capes:**

> «Les capes eviten haver d’augmentar arbitràriament l’especificitat: els components tenen precedència sobre el layout i el reset.»

### 3:10–4:00 — Pàgina del concurs

**Acció:** Obrir `concurs.html`.

**Text suggerit:**

> «La pàgina lliure correspon al concurs literari. Presenta categories, dates i premis i integra components interactius de Bootstrap.»

**Demostració:**

1. Obrir l’acordió de categories.
2. Mostrar les altres seccions.
3. Obrir el modal amb el botó **Veure bases**.
4. Tancar el modal amb **Entesos** o el botó de tancament.

**Punts a destacar:**

- S’utilitza l’acordió per organitzar informació compacta.
- El modal presenta les bases sense abandonar la pàgina.
- Aquesta pàgina té una paleta i un motiu comuns amb la resta del lloc.
- S’utilitzen unitats modernes: `dvh`, `cqi` i `clamp()`.
- També s’utilitza `oklch()` com a format de color en la pàgina lliure.

**Text opcional:**

> «Aquesta pàgina compleix el contingut lliure sense perdre coherència amb la identitat gràfica del projecte.»

### 4:00–4:40 — Sass, dependències i qualitat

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

> «La validació confirma que Stylelint no detecta errors i que Parcel genera el lloc publicable a `dist/`.»

### 4:40–5:00 — Tancament

**Text suggerit:**

> «En resum, el projecte combina una arquitectura Sass reutilitzable, una identitat visual comuna i tècniques CSS modernes. S’han aplicat Grid i Flex, container queries, pseudoclasses funcionals, capes de cascada i components Bootstrap personalitzats. Gràcies per la vostra atenció. Quedem oberts a preguntes.»

### Checklist immediata abans de gravar

- [ ] La pàgina de portada està carregada abans de començar.
- [ ] El port 8123 està disponible.
- [ ] No queden processos Parcel duplicats.
- [ ] El desplegable responsive funciona.
- [ ] Les tres seccions de l’acordió poden obrir-se.
- [ ] El modal pot obrir-se i tancar-se.
- [ ] Les fotografies remotes carreguen o tenen un substitut local preparat.
- [ ] Les eines de l’IDE no mostren arxius irrellevants.
- [ ] El terminal està disponible per a les ordres de validació.
- [ ] La gravació és estable i es pot passar a pantalla completa.

### Referències ràpides per compartir pantalla

- Portada: `src/index.html`.
- Ponents: `src/ponents.html`.
- Article: `src/article.html`.
- Concurs: `src/concurs.html`.
- Variables: `src/assets/styles/_variables.scss`.
- Bootstrap: `src/assets/styles/_dependencies.scss`.
- Stylelint: `.stylelintrc.json`.
- README: `README.md`.
