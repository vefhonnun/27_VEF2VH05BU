# CSS transform

Með `transform` er hægt að færa, snúa, stækka, minnka eða skekkja HTML-stak. Umbreytingin breytir því hvernig stakið birtist en breytir ekki því plássi sem það tekur í venjulegu skipulagi síðunnar. Því getur umbreytt stak skarast við önnur stök.

| Fall | Hvað gerist? | Dæmi |
| --- | --- | --- |
| `translate(x, y)` | Færir stak lárétt og lóðrétt | `translate(20px, -10px)` |
| `rotate()` | Snýr staki | `rotate(45deg)` |
| `scale()` | Stækkar eða minnkar stak | `scale(1.2)` |
| `skew()` | Skekkir stak | `skew(10deg)` |

`transform` býr ekki sjálfkrafa til hreyfingu. Til þess þarf til dæmis `transition`, sem mýkir breytingu milli tveggja staða, eða [`@keyframes`](keyframes.md), sem skilgreinir lykilramma kvikunar.

## Dæmi 1: Hnappur stækkar og snýst

Settu HTML-kóðann í vefsíðu og CSS-kóðann í stílsíðuna:

```html
<button class="hnappur">Sjá nánar</button>
```

```css
.hnappur {
  padding: 1rem 2rem;
  background-color: #145da0;
  color: white;
  border: 0;
  cursor: pointer;
  transition: transform 0.3s ease;
}

.hnappur:hover,
.hnappur:focus-visible {
  transform: scale(1.1) rotate(5deg);
}

@media (prefers-reduced-motion: reduce) {
  .hnappur {
    transition: none;
  }

  .hnappur:hover,
  .hnappur:focus-visible {
    transform: none;
  }
}
```

Þegar músin fer yfir hnappinn eða hann fær lyklaborðsfókus stækkar `scale(1.1)` hann um 10% og `rotate(5deg)` snýr honum um fimm gráður. `transition` lætur breytinguna taka 0,3 sekúndur; án þess birtist nýja staðan strax. Fókusvísir hnappsins er áfram sýnilegur fyrir lyklaborðsnotendur.

## Dæmi 2: Spjald færist til og skekkist

Þetta dæmi notar önnur `transform`-föll. Prófaðu að breyta tölunum til að sjá hvernig staða og lögun spjaldsins breytast.

```html
<div class="spjald">CSS transform</div>
```

```css
.spjald {
  width: 180px;
  padding: 1rem;
  background-color: #dceeff;
  border: 2px solid #145da0;
  transform: translate(30px, 20px) skewX(-10deg);
}
```

`translate(30px, 20px)` færir spjaldið 30 pixla til hægri og 20 pixla niður. `skewX(-10deg)` skekkir það um lárétta ásinn. Textinn er hluti af spjaldinu og umbreytist líka.

Hægt er að sameina mörg föll í einu `transform`-gildi eins og hér. Röð þeirra skiptir máli: til dæmis getur `rotate(45deg) translateX(50px)` gefið aðra niðurstöðu en `translateX(50px) rotate(45deg)`.

## Aðgengi og frekara lesefni

Í fyrra dæminu slekkur `prefers-reduced-motion: reduce` á hreyfingunni fyrir notendur sem hafa óskað eftir minni hreyfingu í kerfisstillingum sínum. Forðastu að láta mikilvægar upplýsingar byggjast eingöngu á hreyfingu.

- [CSS transition og transform](transition-form.md)
- [Kvikun með @keyframes](keyframes.md)
- [MDN: transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
