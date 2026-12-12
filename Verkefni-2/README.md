# Veframmi og grunnþættir vefs

Í þessu verkefni byrjar þú að útfæra vefinn sem þú skipulagðir í
[verkefni 1](../Verkefni-1/README.md). Þú notar Pico CSS sem grunn að
hönnuninni og aðlagar útlit og innihald að þínu viðfangsefni.

## Markmið

- Útfæra vef út frá markmiði, markhópi og forhönnun.
- Nota merkingarbært HTML og Pico CSS til að byggja upp grunnvef.
- Aðlaga liti og letur með eigin CSS og CSS-breytum.
- Hanna sveigjanlegt útlit, töflu og form.
- Búa til SVG-lógó og nýta CSS-stílsetningar sem henta verkefninu.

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

## Pico CSS sem grunnur

Pico stílar marga HTML-þætti sjálfkrafa. Þú getur því byrjað á merkingarbæru
HTML og aðlagað síðan útlitið að stílbragðinu þínu. Skoðaðu
[Pico CSS](https://picocss.com/docs) og
[dæmi og námsefni um Pico](Pico-namsefni/README.md).

Sæktu [Pico-pakkann](https://github.com/picocss/pico/archive/refs/heads/main.zip)
og afritaðu stílsíðuna `css/pico.min.css` úr honum í `css`-möppuna í þínu
verkefni. Búðu einnig til `css/custom.css` fyrir þína eigin stíla. Tengdu
þær í þessari röð í `<head>` á hverri HTML-síðu:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="css/pico.min.css">
<link rel="stylesheet" href="css/custom.css">
```

Þetta dæmi gerir ráð fyrir að HTML-síðan sé í rót verkefnisins. Aðlagaðu
slóðirnar ef þú notar aðra möppuskipan. Með því að tengja `custom.css` á
eftir Pico geturðu yfirskrifað grunnstílana án þess að breyta safninu sjálfu.
Þú getur líka valið eitt af litaþemum Pico í stað `pico.min.css`; athugaðu
þá skráarheitið í pakkanum. Pico styður ljósan og dökkan ham samkvæmt
stillingum notandans, svo prófaðu eigið litaval í báðum.

### Skipulag og útlit

- Notaðu viðeigandi HTML-þætti, til dæmis `<header>`, `<nav>`, `<main>`,
  `<section>` og `<footer>`. Tenglar eiga að leiða á viðeigandi síður eða
  efnisþætti.
- Notaðu [container](https://picocss.com/docs/container) og
  [grid](https://picocss.com/docs/grid) eftir því sem hentar frumgerðinni.
  Vefurinn á að vera læsilegur og nothæfur bæði í síma og á stærri skjám.
- Veldu liti og letur út frá stílbragðinu þínu. Notaðu eigið CSS og að
  minnsta kosti eina [CSS-breytu](https://picocss.com/docs/css-variables)
  til að aðlaga útlitið.
- Settu forsíðumynd sem hæfir viðfangsefninu í þrjár stærðir: small, medium og
  large. Notaðu `<picture>` eða `srcset` svo vafrinn geti valið viðeigandi
  mynd; hver mynd þarf að hafa lýsandi `alt`-texta.
- Búðu til einfalt SVG-lógó fyrir vefinn og veldu tákn sem henta. Notaðu
  [flóknari CSS-stílsetningar](<Flókin stílbrögð/Complex-styles.md>) þar sem
  þær styðja hönnunina. Sjá einnig [SVG og táknletur](SVG.md).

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

## Námsmat: 5%

Við mat er tekið mið af því hvernig lausnin nýtir undirbúning verkefnis 1 og
uppfyllir eftirfarandi:

- **Skipulag:** Skýr leiðsögn, viðeigandi HTML, dálkaskipulag og sveigjanleg
  hönnun.
- **Útlit:** Pico CSS aðlagað að viðfangsefni, lita- og leturval, eigin
  stílar og CSS-breyta, SVG-lógó og forsíðumynd í þremur stærðum.
- **Tafla:** Viðeigandi gögn, skýrir hausar og læsileiki í mismunandi
  skjástærðum.
- **Form:** Reitir og merkingar sem henta tilgangi þess, ásamt viðeigandi
  sannprófun.
- **Frágangur:** Efni og heimildir, virkir tenglar og skrár sem þarf til að
  opna og prófa vefinn.

### Verkefnaskil

Skilaðu vefnum í **.zip** skrá í **Verkefni 2** í Canvas. Láttu HTML-síður,
Pico-stílsíðu, eigin stílsíðu, myndir, SVG-lógó og önnur nauðsynleg gögn fylgja.
Láttu fylgja heimildaskrá og stutta lýsingu á breytingum frá forhönnun, ef
einhverjar eru. Prófaðu að opna vefinn úr afþjöppuðu möppunni.

#### Einkunn verður birt í Canvas

_Gangi þér vel_

---

### Bjargir

- [Pico CSS](https://picocss.com/docs) og [Pico-dæmi](Pico-namsefni/README.md)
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
