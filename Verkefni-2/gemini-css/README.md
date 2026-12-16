# Stílsíðuhönnun með gervigreind

Hér eru skýringar á helstu nýjungunum í nútíma CSS sem við notuðum í stílsíðunni. Allar þessar lausnir eru nú studdar í öllum helstu vöfrum og koma í stað eldri tóla eins og **Sass, Bootstrap** eða **flókin JavaScript**.

1. **light-dark()** og **color-scheme** (Sjálfvirkt og handvirkt Dark Mode)
Áður fyrr þurfti að tvírita allar litabreytur inni í @media (prefers-color-scheme: dark) blokk.
   • Ný virkni: Með því að setja color-scheme: light dark; á :root skilur vafrinn að síðan styður bæði ljóst og dökkt þema. Þá getum við skilgreint báða litina í einni línu með light-dark(ljós-litur, dökkur-litur).
   • Kostur: Helmingi minni kóði og innbyggðir hlutir vafrans (eins og skrunstikur og dagsetningarval) breytast sjálfkrafa líka.

2. Native CSS Nesting (&)

Hreiðrun (nesting) var áður aðalástæðan fyrir því að forritarar notuðu Sass eða Less. Nú er þetta innbyggt í venjulegt CSS.
• Ný virkni: Þú getur sett undirklasa og ástönd (eins og &:hover eða & h3) beint inn í foreldra-blokkina.
• Kostur: Kóðinn verður mun læsilegri og allar reglur sem tilheyra sama íhlut (t.d. .card eða .navbar) haldast á einum stað.

3. color-mix() (Gegnsæir og blandaðir litir)

Í stað þess að búa til sérstakar breytur fyrir gegnsæja liti eða skugga, blandar color-mix() tveimur litum saman á flugi.
• Ný virkni: Í valmyndinni (.navbar) notuðum við color-mix(in srgb, var(--bg) 85%, transparent) til að gera bakgrunninn 85% þéttan og 15% gegnsæjan, sama hvort notandinn er í ljósu eða dökku þema.
• Kostur: Virkar fullkomlega með CSS breytum (var(--accent)), ólíkt eldri rgba() lausnum.

4. :has() og :user-invalid (Snjöll form-villuleit án JavaScript)

:has() er oft kallað „foreldra-veljarinn“ (parent selector) því það leyfir þér að breyta útliti á ytra boxi út frá því sem er inni í því.
• Ný virkni: Reglan .field:has(:user-invalid) fylgist með hvort reiturinn sé ógildur. :user-invalid (önnur nýjung!) bíður þangað til notandinn hefur lokið við að skrifa og farið úr reitnum áður en rauði liturinn birtist.
• Kostur: Engin þörf á JavaScript til að lita bæði textamerkið (<label>) og rammann rauðan við villur.

5. @starting-style og allow-discrete (Mjúkar hreyfingar á <dialog>)

Áður fyrr var nánast ómögulegt að hreyfa (animate) hluti sem fara úr display: none yfir í display: block (eins og sprettiglugga) með hreinu CSS.
• Ný virkni: @starting-style segir vafranum hvernig glugginn á að líta út á fyrsta ramma áður en hann opnast (gegnsær og örlítið neðar), og allow-discrete leyfir transition að virka á display.
• Kostur: Mjúkar opnanir á <dialog> sprettigluggum með aðeins fjórum línum af CSS.

6. text-wrap: balance og text-wrap: pretty (Betri línuskipting)

• balance (á fyrirsagnir): Jafnar lengdina á línum í fyrirsögnum þannig að þú endir ekki með eitt stakt orð hangandi á neðstu línunni.
• pretty (á meginmál): Kemur í veg fyrir svokallaðar „ekjur“ (orphans), þ.e. eitt stakt orð í lok málsgreinar.

7. 100dvh (Dynamic Viewport Height)

Í farsímum gat 100vh oft falið neðsta hluta síðunnar á bak við stikuna í vafranum.
• Ný virkni: 100dvh (dynamic viewport height) reiknar út raunverulega skjáhæð á hverju augnabliki, hvort sem stikan í farsímavafranum er sýnileg eða falin.

8. margin-inline og padding-block (Logical Properties)

Í stað þess að nota margin-left / margin-right eða padding-top / padding-bottom, notum við stefnuóháð eigindi:
• inline: Vísar í lárétta ásinn (vinstri og hægri).
• block: Vísar í lóðrétta ásinn (toppur og botn).
• Kostur: Styttri kóði (padding-block: 4rem; setur bil bæði að ofan og neðan í einni skipun) og styður tungumál sem lesin eru frá hægri til vinstri.
Viltu dýpka skilninginn á einhverri ákveðinni nýjung hér að ofan (t.d. Container Queries eða CSS Grid), eða viltu prófa að búa til sérstakan íhlut (t.d. kort með mynd, verðskrá eða flipa-kerfi) með þessum aðferðum?


---

## Nýungar í CSS stílsetningum

CSS fallið **clamp(lágmark, kjörgildi, hámark)** lætur stærð (eins og leturstærð eða bil) stækka og minnka mjúklega eftir skjástærð, án þess að hún fari nokkurn tímann undir ákveðið lágmark eða yfir ákveðið hámark.
Þetta kemur í staðinn fyrir það að þurfa að skrifa mörg @media queries fyrir síma, spjaldtölvur og tölvuskjái.

Svona virka gildi þrjú í clamp()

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

• Á litlum síma (360px breiður): 4% af 360px er 14.4px. Þar sem það er minna en lágmarkið (24px), notar vafrinn 24px.
• Á spjaldtölvu (800px breið): 4% af 800px er 32px. Þar sem 32px er á milli 24px og 48px, notar vafrinn 32px.
• Á stórum tölvuskjá (1600px breiður): 4% af 1600px er 64px. Þar sem það er hærra en hámarkið (48px), stoppar vafrinn í 48px.

### Hvenær er best að nota clamp()?

• Leturstærðir (font-size): Fyrirsagnir og meginmál sem aðlagast skjánum sjálfkrafa.
• Bil og spássíur (padding, margin, gap): T.d. padding-block: clamp(2rem, 5vw, 6rem); svo síðan hafi meira „andrými“ á stórum skjám en verði ekki of tómleg í síma.
• Breidd á boxum (width): T.d. width: clamp(300px, 50%, 800px);.

### Góð regla (Aðgengi / Accessibility)

Forðastu að nota eingöngu vw í miðjugildinu (eins og 4vw), því ef notandi zoom-ar inn á síðuna í vafranum stækkar vw ekki alltaf með. Betra er að blanda saman rem og vw, eins og við gerðum í grunninum áðan:

```css
font-size: clamp(1.5rem, 1rem + 2.5vw, 3rem);
```

