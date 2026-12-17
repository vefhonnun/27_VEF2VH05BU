# Kvikun (_animation_)

Kvikun í vefhönnun er stýrð breyting á útliti eða stöðu efnis yfir tíma.
Með CSS má nota `transition` til að mýkja breytingu sem verður vegna
aðgerðar notanda, til dæmis þegar hnappur er virkjaður, eða `@keyframes`
til að skilgreina hreyfingu með mörgum skrefum. 

> **Kvikun á að styðja skilning og notkun vefsins, ekki vera skraut eitt og sér.**

## Til hvers er kvikun gagnleg?

- Sýna viðbragð við aðgerð, svo sem þegar hnappur er ýttur á eða valmynd
  opnast.
- Gefa til kynna stöðubreytingu, til dæmis að efni sé að birtast eða að
  aðgerð sé í vinnslu.
- Leiða athygli að mikilvægri breytingu eða hjálpa notanda að skilja
  samband milli tveggja skjáástanda.
- Bæta upplifun þegar hún er hófleg, fyrirsjáanleg og í samræmi við útlit
  og tilgang vefsins.

## Hvað þarf að hafa í huga?

- Hafðu skýran tilgang með hverri hreyfingu. Notandi á að skilja betur
  hvað gerðist eða hvað hann getur gert næst.
- Hafðu hreyfingar stuttar og hóflegar. Þær mega ekki tefja aðgang að efni
  eða gera viðmótið ófyrirsjáanlegt.
- Tryggðu að mikilvægt efni og virkni séu áfram aðgengileg þegar kvikun
  er stöðvuð eða ekki studd. Ekki láta skilaboð birtast aðeins á meðan
  hreyfing stendur yfir.
- Virtu stillingu notanda fyrir minni hreyfingu með
  `prefers-reduced-motion`. það er hægt að merkja þá þætti sem hafa hreyfingu með
  `.animated` og stöðva hana fyrir notendur sem kjósa minni hreyfingu:

```css
@media (prefers-reduced-motion: reduce) {
  .animated {
    animation: none;
    transition: none;
  }

  html {
    scroll-behavior: auto;
  }
}
```

- Prófaðu kvikun með mús, lyklaborði og snertiskjá, auk þess að athuga
  læsileika og afköst á litlum skjám.
- Fyrir einfaldar hreyfingar skaltu helst breyta `transform` og `opacity`.
  Breytingar á eiginleikum eins og `top`, `left`, `width` og `height` geta
  kallað á endurútreikning á síðuskipulagi og valdið hiksti.

### Hvað er ekki skynsamlegt?

- Forðastu endalausa hreyfingu sem hefur engan tilgang, sjálfvirka
  rúllandi texta, blikkandi efni og hraðar hreyfingar sem trufla lestur.
- Ekki láta sjálfvirka myndasýningu eða hreyfingu fela efni, taka stjórn
  af notanda eða endurtaka sig án þess að hægt sé að stöðva hana.
- Ekki nota hreyfingu sem eina leiðina til að sýna mikilvægar upplýsingar
  eða ástand.
- Ekki setja hreyfingu á alla þætti eða ofnota hana til að gera viðmótið
  „líflegra“. Of mikil kvikun getur truflað, valdið óþægindum og gert
  síðuna erfiðari í notkun.

## Verkefni: Bættu kvikun við vefinn þinn

- Bættu við hóflegri viðbragðshreyfingu á hnapp, til dæmis með
  `transform` og `transition`. Gakktu úr skugga um að hún virki við
  notkun með lyklaborði, ekki aðeins `hover`.
- Veldu aðra hreyfingu sem þjónar skýrum tilgangi í vefnum, til dæmis
  að sýna efni eða stöðubreytingu með `@keyframes`.
- Myndasýning (_slideshow_), hafðu í huga að notandi geti stjórnað henni og að myndefnið sé áfram læsilegt.
- Myndasýning þarf að virka í helstu skjástærðum og ekki riðla skipulagi vefsíðunnar.
- Útskýrðu stuttlega tilgang hreyfinganna í skýringatexta `/* ... */` 

---

### Viðbragðshreyfing

- [CSS transform](Námsefni-3/transform.md)
- [CSS transition](Námsefni-3/transition.md)

### Kvikun (_Animation_)

- [CSS kvikun](Námsefni-3/README.md)
- [Kvikun með @keyframes](Námsefni-3/keyframes.md)

---

#### Lesefni

- [Safn, animista.net/](https://animista.net/)
- [Slideshow w3.org](https://www.w3.org/Style/Examples/007/slideshow.en.html#top)
- ["Cubic Bezier" kúrfan](Námsefni-3/CSS-Cubic-Bezier.md)
* [Kvikun (_Bókin um vefforitun_)](https://bok.vefforritun.is/19.kvikun)
* [W3Schools CSS Animation](https://www.w3schools.com/css/css3_animations.asp)
* [CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions)
* [Animation timing funtion](https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timing-function)
* [Animate Style](https://animate.style/)
* [Slideshow CSS](https://css-tricks.com/css-only-carousel/)
* [Cubic Bezier](https://cubic-bezier.com/)
* [CSS Scrolling text](https://blog.hubspot.com/website/scrolling-text-css)
* Kviktákn (_animated symbol_)
  * [CSS &#9776; - X icon](https://www.w3schools.com/howto/howto_css_menu_icon.asp)
  * [Hleðslutákn (_loader symbol_)](https://www.codingnepalweb.com/animated-loader-in-html-css/)
  * [Mælistika (_progress bar_)](https://www.codingnepalweb.com/button-progress-bar-html-css-javascript/)
* [Upptalning með CSS](https://css-tricks.com/animating-number-counters/#aa-the-new-school-css-solution) 

#### SVG kvikun (_Animation_)

* [Góð byrjun í SVG kvikun](https://artificial.design/archives/2018/05/23/svg-animation.html)
* [CSS Tricks - SVG kvikun](https://css-tricks.com/animating-svg-css/)
* [SVG Icons](https://webdesign.tutsplus.com/tutorials/how-to-animate-festive-svg-icons-with-css--webdesign-17658)

_Gangi þér vel_




