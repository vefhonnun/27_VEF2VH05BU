# Veframmi og grunnþættir vefs

Í þessu verkefni byrjar þú að útfæra vefinn sem þú skipulagðir í
[verkefni 1](../Verkefni-1/README.md). Þú getur byggt hönnunina á Pico CSS
eða sett saman eigið stílsíðusafn með nútímalegu CSS.

Áherslan er á að skilja, prófa og aðlaga lausnirnar sjálfur frekar en að
einfaldlega afrita tilbúið safn.

## Markmið

- Útfæra vef út frá markmiði, markhópi og forhönnun.
- Nota merkingarbært HTML til að byggja upp grunnvef.
- Búa til eigið stílsíðusafn eða nota Pico CSS sem grunn og aðlaga það.
- Nýta nútímalegar CSS-nýjungar eins og breytur, hreiðrun, sveigjanlegt
  skipulag og aðgengilegar myndrænar lausnir.
- Notað gervigreind, þar á meðal Copilot, á ábyrgðan hátt til að skoða,
  útskýra og prófa CSS lausnir.
- Hanna sveigjanlegt útlit, töflu og form.
- Búa til SVG-lógó.

## Verkefnalýsing

Byggðu á þeirri kröfulýsingu sem þú valdir í verkefni 1: tónleikum,
tölvuleikjakynningu eða jeppaferð á jökul. Notaðu eigin hugmyndir og
undirbúningsgögn í stað þess að afrita tilbúið útlit.

1. Skoðaðu aftur markmið og markhóp, efnisyfirlit, skipurit, tengiramma,
   stílbragð og frumgerð úr verkefni 1.
2. Útfærðu grunnvefinn og helstu síður eða efnisþætti samkvæmt skipuriti og
   frumgerð. Notandi á að finna þær upplýsingar og næstu skref sem koma fram
   í kröfulýsingunni.
3. Notaðu texta og myndir sem tengjast viðfangsefninu og sem þú hefur heimild
   til að nota. Skráðu heimildir fyrir efni sem þú sækir.
4. Prófaðu vefinn í mismunandi skjástærðum. Ef þú breytir frá forhönnuninni,
   til dæmis vegna prófana, skráðu stuttlega hvað breyttist og hvers vegna.

Vefurinn verður unninn áfram í næstu verkefnum. Áherslan hér er á að koma
efni, skipulagi og grunnútliti í gott horf.

## Stílsíðusafn fyrir verkefnið

Þú hefur tvo möguleika á grunn. Annars vegar geturðu valið Pico CSS sem
grunn, eða búið til eigið stílsíðusafn með hreinu CSS.

Pico stílar merkingarbæra HTML-þætti sjálfkrafa. Ef þú notar Pico skaltu
sækja [Pico-pakkann](https://github.com/picocss/pico/archive/refs/heads/main.zip),
afrita `css/pico.min.css` í `css`-möppuna í verkefninu og bæta við eigin
`css/custom.css` skránni. Tengdu skrárnar í þessari röð:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="css/pico.min.css">
<link rel="stylesheet" href="css/custom.css">
```

Þetta dæmi gerir ráð fyrir að HTML-síðan sé í rót verkefnisins. Aðlagaðu
slóðirnar ef þú notar aðra möppuskipan. Með því að tengja `custom.css` á
eftir Pico geturðu yfirskrifað grunnstílana án þess að breyta safninu sjálfu.
Pico er valkostur, ekki krafa. Þú mátt byggja vefinn með eigin CSS-safni,
til dæmis með endurnýtanlegum klösum, útlitshlutum og stuðlum fyrir
gátlista, kort, valmynd, töflu og form.

Skoðaðu [Pico CSS](https://picocss.com/docs),
[dæmi og námsefni um Pico](Pico-namsefni/README.md) og
[Nýungar í stílsíðuhönnun](Nýungar_CSS/README.md).

### Skipulag og útlit

- Notaðu viðeigandi HTML-þætti, til dæmis `<header>`, `<nav>`, `<main>`,
  `<section>` og `<footer>`. Tenglar eiga að leiða á viðeigandi síður eða
  efnisþætti.
- Notaðu [container](https://picocss.com/docs/container) og
  [grid](https://picocss.com/docs/grid) eftir því sem hentar frumgerðinni.
  Vefurinn á að vera læsilegur og nothæfur bæði í síma og á stærri skjám.
- Veldu liti og letur út frá stílbragðinu þínu. Búðu til eigið safn með
  [CSS-breytum](https://picocss.com/docs/css-variables) fyrir lit, bil,
  letur og radíus. Endurnýtanlegar reglur, t.d. `.container`, `.cluster`,
  `.grid` eða `.card`, eiga að vera á einni stað og nota þær reglulegar
  breytur.
- Notaðu að minnsta kosti **þrjár nútímalegar CSS lausnir** úr
  [Nýjungum í CSS](Nýungar_CSS/README.md), til dæmis `clamp()`,
  hreiðraðar reglur (`&`), `:has()`, `color-mix()`, `light-dark()`,
  sveigjanlegt skipulag, container queries eða `text-wrap`. Skráðu í
  `custom.css` stutta athugasemd um tilgang hverrar nýjunga.
- Láttu lausnirnar byggjast á upphaflegri hönnun. Prófaðu stuðning í
  mörgum vöfrum og settu einfalt varagildi (_fallback_) þar sem skynsamlegt
  er, sérstaklega fyrir fjölbreyttar leiðir.
- Settu forsíðumynd sem hæfir viðfangsefninu í þrjár stærðir: small, medium og
  large. Notaðu `<picture>` eða `srcset` svo vafrinn geti valið viðeigandi
  mynd; hver mynd þarf að hafa lýsandi `alt`-texta.
- Búðu til einfalt SVG-lógó fyrir vefinn og veldu tákn sem henta. Notaðu
  [flóknari CSS-stílsetningar](<Flókin stílbrögð/Complex-styles.md>) þar sem
  þær styðja hönnunina. Sjá einnig [SVG og táknletur](SVG.md).

### Copilot og eigið stílsíðusafn

Copilot getur aðstoðað við að koma á fót safni, útskýra nýja kóða og
draga fram aðgengis- eða samhæfnisvandamál. Þú ert samt ábyrgur fyrir
lausninni, staðfestir stuðning í vafra og prófar niðurstöðuna.

Dæmi um verknað og skipun:

1. Byrjaðu á eigin HTML og stílskilgreiningum, ekki óskum um „fallega vefsíðu“
   eingöngu.
2. Spyrðu Copilot til dæmis:

> Búðu til eigið CSS-safn fyrir þessa merkingarbæru HTML vefsíðu. Notið
> CSS-breytur fyrir lit, bil og letur, hreiðruð CSS, `clamp()` fyrir
> sveigjanlega letur og `color-mix()` fyrir bakgrunn. Leggið stíla í
> endurnýtanlega klasa eins og `.container`, `.cluster`, `.grid` og
> `.card`. Notið eingöngu nýjungar sem hafa skýran stuðning í nútímalegum
> vöfrum og hafið varagildi þar sem það er nauðsynlegt.
> Útskýrið stuttlega hvern blokk og bætið við varalit fyrir `oklch()`
> eða öðrum nýjum litagildum ef nauðsynlegt er.

3. Bíddu ekki óbrotin við svarið. Skoðaðu hverja reglu, prófaðu í lítilli
   skjástærð og breyttu kóðanum þegar hann hæfir ekki viðfangsefninu.
4. Spurðu áfram um eina ákveðna bætingu í einu, til dæmis:
   „Útskýrðu þetta `:has()` dæmi“ eða „Aðlagaðu `@container` regluna þannig
   að hún hafi varagildi ef vafrinn styður ekki container queries.“

Hér er dæmi um hugmyndina að stílbreyturnum sem safnið ætti að byggja á:

```css
:root {
  --color-text: #172033;
  --color-accent: oklch(55% 0.2 250);
  --space-md: clamp(1rem, 0.8rem + 1vw, 1.5rem);
  --radius-md: 0.5rem;
  --text-h1: clamp(2rem, 1.5rem + 2.5vw, 3.5rem);
}

.container {
  width: min(100% - 2rem, 72rem);
  margin-inline: auto;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
  gap: var(--space-md);
}
```

Þetta er dæmigerður grunnur; útlit, litaval og nöfn breyta eiga að vera
aðlöguð að þínu verkefni. Notkun á Copilot þarf að vera sýnileg í vinnunni:
gerð er krafa um stutta lýsingu á því hvaða skipanir þú notaðir, hvað
Copilot lagði til og hvernig þú rannsakaðir eða breyttir tillögunum.

### Tafla

Búðu til töflu með gögnum sem eiga við vefinn, til dæmis tónleikadagskrá,
upplýsingum um leikjapalla eða samanburði á ferðum. Notaðu viðeigandi
töfluhausa og gættu þess að taflan sé læsileg í litlum skjám, til dæmis með
[láréttri skrunun](https://picocss.com/docs/overflow-auto).
Töflur eru ætlaðar fyrir gögn í röðum og dálkum, ekki almennt síðuskipulag.
Sjá [Pico: Table](https://picocss.com/docs/table).

### Form

Settu inn form sem passar við viðfangsefnið, til dæmis fyrirspurn, skráningu
á áhuga eða bókunarbeiðni. Notaðu sýnilega merkingu (`label`) fyrir reiti og
þessar tegundir þar sem þær eiga við: texta, tölvupóst, valhnappa, gátreiti,
vallista og textasvæði. Merktu nauðsynlega reiti með `required` og notaðu
viðeigandi tegundir, svo sem `type="email"`, til að vafrinn geti sannreynt
innslátt.

Pico stílar formið en tekur ekki sjálft við eða geymir gögn. Ekki er krafist
virkrar sendingar í þessu verkefni; gerðu notanda skýrt að formið sé
til sýnis ef engin móttaka er til staðar. Sjá
[Pico: Forms](https://picocss.com/docs/forms) og
[sannprófun formgagna](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation).

### SVG Tákn - _Scalable vector graphic logo_

Nú bætir þú við sérstöku táknmerki og táknletursafni sem passa við efni
vefsins. Notaðu [námsefnið um SVG og táknletur](SVG/README.md) og
[ítarlegri leiðbeiningar um SVG](SVG/SVG.md) til að kanna bæði vektorritun
og innflutning tákns í IcoMoon.

- **SVG-lógó:** Búðu til eigin, einfalt lógó í Inkscape eða öðru
  vektorteikniforriti. Lógóið á að endurspegla viðfangsefnið og vera
  skalanlegt í mismunandi skjástærðum.
- Settu lógóið á aðgengilegan stað, helst efst á hverri síðu, og notaðu
  `<img>` með lýsandi `alt`-texta eða innfellt `<svg>` með skýru `<title>`.
- Lógóið skalast með breidd eða `clamp()` í stílsíðunni og má ekki missa
  skýrleika, skekkjast eða verða of stórt á litlum skjá.
- **Táknletur:** Búðu til eigið safn með IcoMoon. Veldu að minnsta kosti
  þrjú tákn sem eiga við efnið, t.d. í efnisyfirlit, tengla og
  `<footer>`.
- Afritaðu völdu leturskrárnar og `style.css` úr IcoMoon möppunni í
  verkefnið, tengdu stílsíðuna og notaðu táknin með viðeigandi klössum og
  aðgengilegum texta eða `aria-label`.
- Skráðu heimildir fyrir tákn og SVG efnið sem þú sækir eða breytir.

Copilot getur aðstoðað við að:

- útskýra hugmyndina á bak við lógóið og setja fram einfalda útlitshugmynd,
- skrifa grunn HTML og CSS fyrir skalandi SVG eða táknletur,
- finna möguleg aðgengisvandamál, eða
- draga saman skrefin í IcoMoon.

Notaðu hugmyndirnar sem upphaf, en teiknið eigið lógó og ákvarðið sjálf
hvaða tákn passa við vefinn. Leyfðu ekki Copilot að velja lokahönnunina
eða staðfesta að táknin séu aðgengileg án þess að þú prófir lausnina sjálfur.

Dæmi:

```html
<header>
  <a href="index.html" aria-label="Forsíða">
    <img src="svg/logo.svg" alt="Lógó fyrirtækisins" width="180">
  </a>
</header>
```

### Markmið

Taktu mið af því hvernig verkefnalausnin nýtir undirbúning 1. verkefnis:

- **Skipulag:** Skýr leiðsögn, viðeigandi HTML, dálkaskipulag og sveigjanleg
  hönnun.
- **Útlit:** Stílsíðusafn aðlagað að viðfangsefni, lita- og leturval,
  eigin stílar, endurnýtanlegir CSS-þættir, að minnsta kosti þrjár
  nútímalegar CSS lausnir, SVG-lógó og forsíðumynd í þremur stærðum.
- **Tafla:** Viðeigandi gögn, skýrir hausar og læsileiki í mismunandi
  skjástærðum.
- **Form:** Reitir og merkingar sem henta tilgangi þess, ásamt viðeigandi
  sannprófun.
- **Frágangur:** Efni og heimildir, virkir tenglar og skrár sem þarf til að
  opna og prófa vefinn.
- **SVG tákn** - lógó teiknað í vektor teikniforriti
- **Táknletursafn** notað í efnisyfirliti

<!--
### Verkefnaskil

Skilaðu vefnum í **.zip** skrá í **Verkefni 2** í Canvas. Láttu HTML-síður,
Pico-stílsíðu ef hún er notuð, eigið CSS-safn, myndir, SVG-lógó og önnur
nauðsynleg gögn fylgja. Láttu fylgja heimildaskrá, stutta lýsingu á
breytingum frá forhönnun og stutta lýsingu á Copilot-aðstoðinni: hvaða
skipanir voru notaðar, hvernig tillögur voru metnar og hvaða breytingar þú
gerðir sjálfur. Prófaðu að opna vefinn úr afþjöppuðu möppunni.

#### Einkunn verður birt í Canvas  -->

_Gangi þér vel_

---

### Bjargir

- [Pico CSS](https://picocss.com/docs) og [Pico-dæmi](Pico-namsefni/README.md)
- [Nýungar í stílsíðuhönnun](Nýungar_CSS/README.md)
- [Nútímalegar CSS lausnir – MDN](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [SVG og táknletur](SVG/README.md)
- [Litir](https://picocss.com/docs/colors) og
  [ljós og dökk litaþemu](https://picocss.com/docs/color-schemes)
- [Letur](https://picocss.com/docs/typography),
  [tenglar](https://picocss.com/docs/link) og
  [hnappar](https://picocss.com/docs/button)
- [CSS-breytur – MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [Sveigjanlegar myndir – MDN](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Responsive_images)
- [HTML-töflur – MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
- [Form – MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
- [Myndbönd um VEFÞ2VH05BU](https://vefhonnun.github.io/video/)
