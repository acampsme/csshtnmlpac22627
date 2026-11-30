# Tècniques CSS i requisits tècnics

## CSS Grid i fallback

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

## Flexbox

La pàgina de ponents utilitza:

- `display: flex`.
- `flex-wrap: wrap`.
- Amplades calculades amb `calc(...)`.
- Gap coherent entre targetes.

No s’utilitzen utilitats Bootstrap `.row` ni `.col-*` per a aquesta retícula.

## Container queries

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

## Pseudoclasses funcionals

A la pàgina de l’article:

- `:has(.lead)` detecta quan el cos conté la introducció principal i personalitza el text.
- `:is(h2, h3)` agrupa l’estil dels títols secundaris i evita duplicar regles.

Les pseudoclasses tenen una finalitat: detectar estructura i agrupar seleccions relacionades, no substituir incorrectament classes semàntiques.

## Capes de cascada

La portada i l’article defineixen `@layer reset, layout, components`. Això estableix la prioritat de cascada:

1. `reset`.
2. `layout`.
3. `components`.

Els components poden sobrescriure les regles de layout sense augmentar arbitràriament l’especificitat.

## Noves unitats i colors

La pàgina lliure combina:

- `dvh` per a altures dependents de la finestra visible.
- `cqi` i `cqw` per a tipografies i dimensions basades en el contenidor.
- `clamp()` per a valors fluidament escalables.
- `oklch()` per a un fons de color perceptualment coherent.

## Bootstrap responsive

Es conserva la navegació col·lapsable de Bootstrap i els components interactius. Els estils propis personalitzen la mateixa estructura sense eliminar la semàntica ni l’accés per teclat dels components.
