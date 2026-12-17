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

| Value  |  Description |
| ---- | ---- |
| none	  	|  Defines that there should be no transformation	|
| matrix(n,n,n,n,n,n)		|  Defines a 2D transformation, using a matrix of six values	|
| translate(x,y)  |  Defines a 2D translation	|
| translate3d(x,y,z)		|  Defines a 3D translation	|
| translateX(x)  |  Defines a translation, using only the value for the X-axis	|
| translateY(y)  |  Defines a translation, using only the value for the Y-axis	|
| translateZ(z)  |  Defines a 3D translation, using only the value for the Z-axis	|
| scale(x,y)  	|  Defines a 2D scale transformation	|
| scale3d(x,y,z)  |  Defines a 3D scale transformation	|
| scaleX(x)  	|  Defines a scale transformation by giving a value for the X-axis	|
| scaleY(y)  	|  Defines a scale transformation by giving a value for the Y-axis	|
| scaleZ(z)  	|  Defines a 3D scale transformation by giving a value for the Z-axis|	
| rotate(angle)  |  Defines a 2D rotation, the angle is specified in the parameter	|
| rotate3d(x,y,z,angle)	|  Defines a 3D rotation	|
| rotateX(angle)  |  Defines a 3D rotation along the X-axis	|
| rotateY(angle)  |  Defines a 3D rotation along the Y-axis	|
| rotateZ(angle)  |  Defines a 3D rotation along the Z-axis	|
| skew(x-angle,y-angle)	|  Defines a 2D skew transformation along the X- and the Y-axis	|
| skewX(angle)  |  Defines a 2D skew transformation along the X-axis	|
| skewY(angle)  |  Defines a 2D skew transformation along the Y-axis	|
| perspective(n)  |  Defines a perspective view for a 3D transformed element |

### Aðgengi og leshæfni

Notandi eða kerfistjóri getur breytt `prefers-reduced-motion: reduce` á hreyfingum í kerfisstillingum sínum eða fyrirtækis. Forðastu að láta mikilvægar upplýsingar byggjast eingöngu á hreyfingu.

![aðgengi](img/Accessibility-VisualEffects.png)

---

_Sjá einnig_ 

- [CSS transition](transition.md)
- [Kvikun með @keyframes](keyframes.md)

#### Bjargir

- [TRANSITION w3schools](https://www.w3schools.com/cssref/css3_pr_transition.asp)  
- [MDN: transform](https://developer.mozilla.org/en-US/docs/Web/CSS/transform)
- [MDN: Using CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations)

