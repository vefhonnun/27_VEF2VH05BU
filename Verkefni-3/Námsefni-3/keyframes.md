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
