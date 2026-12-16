# Nýungar í stílsíðuhönnun 

> Vefsíðuhönnun með CSS stílum hefur verið í stöðugri þróun frá því að internetið var aðgengilegt. Nú til dags eru staðlaðar CSS lausnir orðnar mjög öflugar og eru nú studdar í öllum helstu vöfrum og geta komið í stað eldri lausna eins og **Sass, Bootstrap** eða **JavaScript**.  

1. **light-dark()** og **color-scheme** (Sjálfvirkt og handvirkt Dark Mode). Áður fyrr þurfti að tvírita allar litabreytur inni í @media (prefers-color-scheme: dark) blokk.
	* **Ný virkni**: Með því að setja color-scheme: light dark; á `:root` skilur vafrinn að síðan styður bæði ljóst og dökkt þema. Þá getum við skilgreint báða litina í einni línu með `light-dark` (ljós-litur, dökkur-litur).
	* Kostur: Helmingi minni kóði og innbyggðir hlutir vafrans (eins og skrunstikur og dagsetningarval) breytast sjálfkrafa líka.

2. *Native CSS Nesting* **(&)**.  Hreiðrun (nesting) var áður aðalástæðan fyrir því að forritarar notuðu Sass eða Less. _Nú er þetta innbyggt í venjulegt CSS_.
	* **Ný virkni**: Þú getur sett hulduklasa eða afkomanda (eins og `&:hover` eða `& h3`) beint inn í foreldra-blokkina.
	* Kostur: Kóðinn verður mun læsilegri og allar reglur sem tilheyra sama íhlut (t.d. _.card_ eða _.navbar_) haldast á einum stað.

3. **color-mix()** (Gegnsæir og blandaðir litir). Í stað þess að búa til sérstakar breytur fyrir gegnsæja liti eða skugga, blandar color-mix() tveimur litum saman á flugi.
	* **Ný virkni**: Í valmyndinni (_.navbar_) notuðum við `color-mix(in srgb, var(--bg) 85%, transparent)` til að gera bakgrunninn 85% þéttan og 15% gegnsæjan, sama hvort notandinn er í ljósu eða dökku þema.
	* Kostur: Virkar fullkomlega með CSS breytum `(var(--accent))`, ólíkt eldri rgba() lausnum.

4. **:has()** og **:user-invalid** (Snjöll form-villuleit án JavaScript). `:has()` er oft kallað „foreldra-veljarinn“ (_parent selector_) því það leyfir þér að breyta útliti á ytra boxi út frá því sem er inni í því.
	* **Ný virkni**: Reglan `.field:has(:user-invalid)` fylgist með hvort reiturinn sé ógildur. :user-invalid (önnur nýjung!) bíður þangað til notandinn hefur lokið við að skrifa og farið úr reitnum áður en rauði liturinn birtist.
	* Kostur: Engin þörf á JavaScript til að lita bæði textamerkið (`<label>`) og rammann rauðan við villur.

5. **@starting-style** og *allow-discrete* (Mjúkar hreyfingar á `<dialog>`). Áður fyrr var nánast ómögulegt að hreyfa (animate) hluti sem fara úr display: none yfir í display: block (eins og sprettiglugga) með hreinu CSS.
	* **Ný virkni**: `@starting-style` segir vafranum hvernig glugginn á að líta út á fyrsta ramma áður en hann opnast (gegnsær og örlítið neðar), og allow-discrete leyfir transition að virka á display.
	* Kostur: Mjúkar opnanir á `<dialog>` sprettigluggum með aðeins fjórum línum af CSS.

6. **text-wrap: balance** og **text-wrap: pretty** (Betri línuskipting)
	* **balance** (á fyrirsagnir): Jafnar lengdina á línum í fyrirsögnum þannig að þú endir ekki með eitt stakt orð hangandi á neðstu línunni.
	* **pretty** (á meginmál): Kemur í veg fyrir svokallaðar „ekkjur“ (_orphans_), þ.e. eitt stakt orð í lok málsgreinar.

7. **100dvh** (Dynamic Viewport Height). Í farsímum gat 100vh oft falið neðsta hluta síðunnar á bak við stikuna í vafranum.
	* **Ný virkni**: 100dvh (dynamic viewport height) reiknar út raunverulega skjáhæð á hverju augnabliki, hvort sem stikan í farsímavafranum er sýnileg eða falin.

8. **margin-inline** og **padding-block** (_Logical Properties_). Í stað þess að nota `margin-left` / `margin-right` eða `padding-top` / `padding-bottom`, notum við stefnuóháð eigindi:
	* **inline**: Vísar í lárétta ásinn (vinstri og hægri).
	* **block**: Vísar í lóðrétta ásinn (toppur og botn).
	* **Kostur**: Styttri kóði (`padding-block: 4rem`; setur bil bæði að ofan og neðan í einni skipun) og styður tungumál sem lesin eru frá hægri til vinstri.

---

### clamp()

CSS fallið **clamp(lágmark, kjörgildi, hámark)** lætur stærð (eins og leturstærð eða bil) stækka og minnka mjúklega eftir skjástærð, án þess að hún fari nokkurn tímann undir ákveðið lágmark eða yfir ákveðið hámark.
Þetta kemur í staðinn fyrir það að þurfa að skrifa mörg @media queries fyrir síma, spjaldtölvur og tölvuskjái.

**Svona virka gildi þrjú í clamp()**

Fallið tekur inn þrjú gildi aðskilin með kommu:

```css
font-size: clamp(1rem, 2.5vw, 2rem);
```

1. Lágmark (1rem / 16px): Gildið fer aldrei neðar en þetta, sama hversu lítill síminn er.
2. Kjörgildi (2.5vw): Þetta er „kvika“ gildið. vw stendur fyrir viewport width (breidd gluggans). Á meðan útreikningurinn á 2.5vw er á milli lágmarks og hámarks, þá stækkar og minnkar letrið mjúklega með skjánum.
3. Hámark (2rem / 32px): Gildið fer aldrei hærra en þetta, sama hversu risastór skjárinn verður.

Hagnýtt dæmi skref fyrir skref

Ímyndum okkur að við séum með fyrirsögn:

```css
h1 {
  font-size: clamp(1.5rem, 4vw, 3rem);
  /* Lágmark: 24px | Kjörgildi: 4% af skjábreidd | Hámark: 48px */
}
```

* Á litlum síma (360px breiður): 4% af 360px er 14.4px. Þar sem það er minna en lágmarkið (24px), notar vafrinn 24px.
* Á spjaldtölvu (800px breið): 4% af 800px er 32px. Þar sem 32px er á milli 24px og 48px, notar vafrinn 32px.
* Á stórum tölvuskjá (1600px breiður): 4% af 1600px er 64px. Þar sem það er hærra en hámarkið (48px), stoppar vafrinn í 48px.

### Hvenær er best að nota clamp()?

* Leturstærðir (font-size): Fyrirsagnir og meginmál sem aðlagast skjánum sjálfkrafa.
* Bil og spássíur (padding, margin, gap): T.d. padding-block: clamp(2rem, 5vw, 6rem); svo síðan hafi meira „andrými“ á stórum skjám en verði ekki of tómleg í síma.
* Breidd á boxum (width): T.d. width: clamp(300px, 50%, 800px);.

### Góð regla (Aðgengi / Accessibility)

Forðastu að nota eingöngu vw í miðjugildinu (eins og 4vw), því ef notandi zoom-ar inn á síðuna í vafranum stækkar vw ekki alltaf með. Betra er að blanda saman rem og vw, eins og við gerðum í grunninum áðan:

```css
font-size: clamp(1.5rem, 1rem + 2.5vw, 3rem);
```
---

## Hvernig notum við `calc()` í CSS?

`calc()` leyfir þér að reikna gildi í CSS með mismunandi mælieiningum. Það er gagnlegt þegar þú þarft að draga eða leggja saman bil, breiddir eða aðrar tölur.

```css
.container {
  width: calc(100% - 2rem);
}
```

Hér er `.container` 100% breið, en 2rem eru dregin frá. Þetta virkar vel þegar síðan á að halda utan um fast bil.

### Reikniaðgerðir

`calc()` styður þessar aðgerðir:

* `+` til að leggja saman
* `-` til að draga frá
* `*` til að margfalda
* `/` til að deila

Umhverfin `+` og `-` þurfa alltaf að vera með bilum sitt hvoru megin við táknið.

```css
.box {
  width: calc(50% - 1rem);
  height: calc(100vh - 80px);
  padding: calc(1rem + 10px);
  font-size: calc(1.5rem * 1.2);
}
```

### Notkun með CSS breytum

`calc()` má líka vinna með breytum:

```css
:root {
  --gap: 1rem;
  --sidebar-width: 260px;
}

.main {
  width: calc(100% - var(--sidebar-width) - (2 * var(--gap)));
  gap: var(--gap);
}
```

### Dæmi um sveigjanlega skipulag

Þú getur auðveldlega deilt grid í þrjá jafna dálka, að teknu tilliti til bila:

```css
.grid {
  --gap: 1rem;
  display: grid;
  grid-template-columns: repeat(3, calc((100% - (2 * var(--gap))) / 3));
  gap: var(--gap);
}
```

### Litlar breytileikar

`calc()` er sérstaklega gagnlegt með `clamp()`:

```css
h1 {
  font-size: clamp(1.5rem, calc(1rem + 2vw), 3rem);
}
```

Athugaðu að morg CSS-eigendi, eins og `width`, `margin`, `padding`, `height`, `font-size` og `gap`, styðja `calc()`. Frekari upplýsingar má finna í [skjalagerð MDN um `calc()`](https://developer.mozilla.org/en-US/docs/Web/CSS/calc).

---

## Hvernig notum við OKLCH-litir í CSS?

OKLCH er CSS litakerfi sem er byggt á skynjun mannsins á litum. Samkvæmt OKLab kerfinu segir **L** hvað liturinn er bjartur, **C** ákvarðar litstyrk hans og **H** ákvarðar litbrigði með gráðum á litahring.

```css
:root {
  --color-primary: oklch(55% 0.2 250);
  --color-primary-light: oklch(75% 0.15 250);
  --color-primary-dark: oklch(35% 0.15 250);
}
```

* **L — Lightness (birtustig):** Gildi frá `0%` (svart) til `100%` (hvítur).
* **C — Chroma (litstyrkur):** Gildi frá `0` (grátt) og upp eftir. Hærra gildi gefur litríkari lit.
* **H — Hue (litbrigði):** Gráður á litahringnum, til dæmis rautt ~`25deg`, gult ~`90deg`, grænt ~`145deg`, blátt ~`250deg` og fjólublátt ~`300deg`.

### Hagnýtt dæmi

```css
button {
  background-color: oklch(55% 0.2 250);
  color: oklch(98% 0.02 250);
  border: 2px solid oklch(45% 0.18 250);
}

button:hover {
  background-color: oklch(48% 0.2 250);
}
```

### Gegnsæi í OKLCH

Mögulegt er að bæta alfa-gildi við, til dæmis `0.6` fyrir 60% gegnsæi:

```css
.overlay {
  background: oklch(20% 0.05 250 / 0.6);
}
```

### Kostir OKLCH

* Litir með sama birtustig virðast jafnbjartir.
* Auðveldara er að búa til einsleitar litasamsíður með því að breyta aðeins birtustigi.
* Litrófið styður stærra snið (P3) á skjám sem styðja það.
* Kóði er læsilegri en margir blandaðir `hsl()` eða `rgb()` litir.

OKLCH er stutt í flestum nútímavöfrum. Ef vefur þarf að virka í gömlum vöfrum er hægt að setja fallback-lit á undan:

```css
.card {
  background: #1f2937;
  background: oklch(28% 0.04 250);
  color: white;
  color: oklch(98% 0.01 250);
}
```

Frekari upplýsingar má finna í [skjalagerð MDN um `oklch()`](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value/oklch) og [litanotkunarverkfæri MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_colors).

> Hér er aðeins hluti af CSS nýungum talin upp sem gagnast þér sem vefhönnuði.  Aðrar nýungar er svo hægt að fræðast um með aðstoð gervigreindar.

---

## Fleiri nýjar CSS nýjungar og eigindi

* **Container Queries** (`@container`) gera það mögulegt að stíla íhluti út frá stærð nálægs foreldis í stað breiddar alls vafraglugga.
* **`:is()` og `:where()`** hjálpa til við að flokka mörg val og gera CSS-reglur styttri. Munurinn er sá að `:is()` tekur á sig sérstöðustu þar sem `:where()` hefur sérstöðu núll.
* **`@layer`** skilgreinir röðun stílblokka og auðveldar samruna af grunnstílum, íhlutum og sérsniðnum stílum.
* **CSS-þvermál og hlutföll** eins og `width: fit-content`, `min()`, `max()` og `aspect-ratio` auðvelda sveigjanlega stærðarútreikninga.
* **`scroll-snap-type` og `scroll-snap-align`** gera skýrri og stöðugri rúllun milli svæða, eins og spjaldraða eða myndasýninga.
* **`overscroll-behavior`** stjórnar því hvað gerist þegar skrun nær lokum rúluskilríms.
* **`backdrop-filter`** notar ógegnsæja eða óskýrð bakgrunnsáhrif eins og þokun (`blur()`) á bakviðstæðum yfirborðum.
* **`accent-color`** breytir litar yfir á innbyggð form, til dæmis gátreiti, útvarpshnappa og staðfestingargluggahnappar.
* **`object-fit` og `object-position`** stjórna því hvernig mynd eða myndband passar inn í ákveðið box án þess að togtapist eða skekkist.
* **View Transitions** gera mjúka umbreytingu á milli staða eða síðna með `::view-transition-*` stílum og `document.startViewTransition()`.
* **Anchor Positioning** gerir það mögulegt að tengja staðsetningu eins elements við annað element með `anchor-name` og `position-anchor`.
* **Scroll-driven Animations** tengja hreyfimynd við skrunstöðu með `animation-timeline`, án þess að nota JavaScript.

Frekari útskýringar, hagnýt dæmi og vafrastudning má finna á [CSS verkefnasíðunni hjá MDN](https://developer.mozilla.org/en-US/docs/Web/CSS) og á [CSS nýjungasíðunni hjá Chrome for Developers](https://developer.chrome.com/blog).
