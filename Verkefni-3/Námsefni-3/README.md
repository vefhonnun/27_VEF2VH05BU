# Kvikun (animation)

CSS kvikun (**animation**) er leið til að láta HTML-stök breytast úr einu útliti yfir í annað á ákveðnum tíma. Ólíkt einföldum „transition“ (sem þarf kveikju eins og músarsmell), getur CSS animation keyrt sjálfkrafa og verið mjög flókin.

Hér eru tveir meginhlutar sem þarf til að búa til kvikun:

---

### 1. @keyframes (Handritið)
Þetta er staðurinn þar sem þú skilgreinir „lykilrammana“. Þú segir vafranum hvernig hluturinn á að líta út á ákveðnum tímapunktum (t.d. í byrjun, miðju og enda).

* **0% (eða `from`):** Upphafsstaða.
* **50%:** Miðja hreyfingarinnar.
* **100% (eða `to`):** Lokastaða.

---

### 2. Animation eiginleikinn (Leikstjórinn)
Þegar þú ert búinn að búa til handritið með `@keyframes`, þarftu að segja ákveðnu staki (t.d. mynd eða hnappi) að nota það. Þar stillir þú:

* **`animation-name`**: Hvaða `@keyframes` á að nota.
* **`animation-duration`**: Hversu margar sekúndur hreyfingin á að taka.
* **`animation-iteration-count`**: Hversu oft á að endurtaka (t.d. `3` sinnum eða `infinite` fyrir endalaust).
* **`animation-timing-function`**: Hraðaferillinn (t.d. `linear` fyrir jafnan hraða eða `ease-in-out`).

---

### Af hverju að nota þetta?
* **Sjálfvirkni:** Þú getur búið til bakgrunna sem hreyfast eða tákn sem athuga athygli án þess að notandinn geri neitt.
* **Afköst:** CSS kvikanir eru keyrðar beint af vafranum og eru yfirleitt mun mýkri en kvikanir sem nota JavaScript.
* **Engin flækjustig:** Þú þarft ekkert utanaðkomandi safn eða flókinn kóða; allt sem þú þarft er innbyggt í vafrann.

Dæmi:

```HTML
<div class="kvikun"></div>
```
### CSS

```CSS
.kvikun {
  width: 100px;
  height: 100px;
  background-color: red;
  position: relative;
  animation-name: example;
  animation-duration: 4s;
  animation-iteration-count: infinite;
}

@keyframes example {
  0%   {background-color:red; left:0px; top:0px;}
  25%  {background-color:yellow; left:200px; top:0px;}
  50%  {background-color:blue; left:200px; top:200px;}
  75%  {background-color:green; left:0px; top:200px;}
  100% {background-color:red; left:0px; top:0px;}
}
```

### Eiginleikar (properties)

| Value  |  Description |
| ---- | ---- |
| animation-name: | Specifies the name of the keyframe you want to bind to  the selector   |
| animation-duration  | Specifies how many seconds or milliseconds an animation takes to complete  |
| animation-timing-function	| Specifies the speed curve of the animation  |
| animation-delay  | Specifies a delay before the animation will start  |
| animation-iteration-count	| Specifies how many times an animation should be played  |
| animation-direction  | Specifies whether or not the animation should play in reverse on alternate cycles  |
| animation-fill-mode  | Specifies what values are applied by the animation outside the time it is executing  |
| animation-play-state  | Specifies whether the animation is running or paused  |

**Animation** is actually a shorthand for eight subproperties:

` animation: duration timing delay iteration direction fill play name; `

```CSS
    /* @keyframes duration | easing-function | delay |
    iteration-count | direction | fill-mode | play-state | name */
    animation: 3s ease-in 1s 2 reverse both paused slide-in;
    
    /* @keyframes duration | easing-function | delay | name */
    animation: 3s linear 1s slide-in;
    
    /* two animations */
    animation:
      3s linear slide-in,
      3s ease-out 5s slide-out;
```

> Note: for the shorthand to work properly, make sure you list the values in the same order as listed above. As you're using the shorthand, there's no need to list the subproperties – you just need to define the values you need. You don't need to use all of the subproperties, but animation-name and animation-duration are necessary for the CSS animation property to work as intended.

heimild: [W3School Animation](https://www.w3schools.com/cssref/css3_pr_animation.asp)

---





---

# Kvikun með CSS @keyframes

CSS-kvikun breytir útliti staks yfir tíma. Með `@keyframes` skilgreinum við lykilramma: hvernig stakið á að líta út á tilteknum stöðum í kvikuninni. Vafrinn reiknar út millistigin.

- `0%` eða `from` er upphaf einnar umferðar.
- `50%` er miðja umferðarinnar.
- `100%` eða `to` er lok umferðarinnar.

Síðan tengjum við lykilrammana við stak með `animation-name` og stillum meðal annars `animation-duration`. Ólíkt `transition` getur kvikun hafist sjálfkrafa og innihaldið fleiri en tvö stig.

## Dæmi 1: Bolti svífur upp og niður

Settu HTML-kóðann í vefsíðu og CSS-kóðann í stílsíðuna:

```html
<div class="bolti" aria-hidden="true"></div>
```

```css
.bolti {
  width: 80px;
  height: 80px;
  margin: 60px;
  border-radius: 50%;
  background-color: #c0392b;
  animation-name: svif;
  animation-duration: 2s;
  animation-timing-function: ease-in-out;
  animation-iteration-count: infinite;
}

@keyframes svif {
  0%, 100% {
    transform: translateY(0);
  }

  50% {
    transform: translateY(-40px);
  }
}

@media (prefers-reduced-motion: reduce) {
  .bolti {
    animation: none;
  }
}
```

Nafnið `svif` tengir `animation-name` við `@keyframes svif`. Boltinn byrjar á sínum stað, færist 40 pixla upp þegar hálfur tíminn er liðinn og snýr aftur á upphafsstað. Ein umferð tekur tvær sekúndur og `infinite` endurtekur hana. `ease-in-out` hægir á hreyfingunni í upphafi og lok hvers bils milli lykilramma. Boltinn er aðeins skraut og er því falinn fyrir skjálesurum með `aria-hidden`.

## Dæmi 2: Tilkynning birtist

Hér keyrir kvikunin einu sinni. Tilkynningin er sýnileg í grunnstílnum svo hún sé líka læsileg þegar hreyfing er óvirk.

```html
<p class="tilkynning">Velkomin á vefinn!</p>
```

```css
.tilkynning {
  padding: 1rem;
  background-color: #dceeff;
  color: #123;
  animation: birtast 0.8s ease-out;
}

@keyframes birtast {
  from {
    opacity: 0;
    transform: translateX(30px);
  }

  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .tilkynning {
    animation: none;
  }
}
```

Tilkynningin byrjar gagnsæ, 30 pixlum hægra megin við lokastöðuna, og færist svo á sinn stað um leið og hún birtist. Styttingin `animation: birtast 0.8s ease-out` gefur upp nafn, lengd og hraðaferil. Þar sem enginn endurtekningafjöldi er tilgreindur keyrir kvikunin einu sinni.

## Aðgengi og frekara lesefni

`prefers-reduced-motion: reduce` slekkur á kvikununum þegar notandi hefur óskað eftir minni hreyfingu. Notaðu hóflega hreyfingu og tryggðu að efni sé áfram aðgengilegt án hennar.

_Sjá einnig_

- [CSS transform með dæmum](transform.md)
- [Yfirlit um kvikun](README.md)

#### Bjargir

- [TRANSITION w3schools](https://www.w3schools.com/cssref/css3_pr_transition.asp)  
- [MDN: Using CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations)


### Sýnidæmi

1. [Code pen](https://codepen.io/rokobuljan/pen/XXzqKQ)
1.  [Code pen](https://codepen.io/maheshambure21/pen/qZZrxy)
1.  [Code pen](https://codepen.io/paulnoble/pen/ZYOzLG)
1.  [Code pen](https://codepen.io/jaskiranchhokar/pen/wmGXav)

#### Kvikun - Animation

* [Animista](https://animista.net/)
* [W3Schools CSS Animation](https://www.w3schools.com/css/css3_animations.asp)
* [CSS transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Transitions/Using_CSS_transitions)
* [Animate Style](https://animate.style/)
* [Slideshow w3.org](https://www.w3.org/Style/Examples/007/slideshow.en.html#top)
* [Slideshow CSS](https://css-tricks.com/css-only-carousel/)
* [CSS Scrolling text](https://blog.hubspot.com/website/scrolling-text-css)
* [CSS &#9776; - X icon](https://www.w3schools.com/howto/howto_css_menu_icon.asp)
* [Cubic Bezier](https://cubic-bezier.com/)
* Safnsíður
  * [Slideshow 40 dæmi. 2026](https://prismic.io/blog/css-sliders)
  * [CSS Text Animations](https://freefrontend.com/css-text-animations/)
  * [CSS3 slideshow dæmi](https://codeshack.io/pure-css3-image-slideshow-example/)
  * [28 Slideshow dæmi](https://freefrontend.com/css-slideshows/)
  * [skjá-skvettur (Splash-screens)](https://speckyboy.com/splash-screen-design/)

#### SVG kvikun (_Animation_)

* [Góð byrjun í SVG kvikun](https://artificial.design/archives/2018/05/23/svg-animation.html)
* [CSS Tricks - SVG kvikun](https://css-tricks.com/animating-svg-css/)
* [SVG Icons](https://webdesign.tutsplus.com/tutorials/how-to-animate-festive-svg-icons-with-css--webdesign-17658)

