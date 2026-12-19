Instellingen voor de hele site. Een pagina kan elk van deze blokken zelf ook bevatten:
bij [site], [stijl] en [kleuren] vervangt de pagina alleen de regels die ze zelf noemt,
bij [thema …], [menu] en [footer] het hele blok. Deze tekst (vóór de eerste markering) wordt niet getoond.

[stijl] en [kleuren] bevatten precies wat je op Kies je stijl (stijl.html) kiest. Die pagina levert
beide blokken compleet op: vervang ze hier in hun geheel door wat je daar kopieert of gemaild krijgt.
[site] bevat de rest: wat bij de site hoort, en de maten die je niet in de stijlkiezer kiest.

De kleuren hebben namen naar hun rol (licht, zacht, donker, primair, secundair, accent),
niet naar hun tint. Zo kun je het hele palet vervangen zonder dat er één thema hoeft te veranderen.

Verplicht zijn titel (in [site]) en font-koppen, font-tekst en thema (in [stijl]).
Zonder de andere regels geldt de standaard uit code/styles.css.
Getallen zijn pixels (maten) of seconden (tijden); een CSS-maat als 2rem of 300ms mag ook.

[site]
naam: Nubbit Slim
logo: images/logo.svg
titel: Nubbit Slim · een professionele website, zonder gedoe
beschrijving: Nubbit maakt je website snel en voor een lage prijs: weinig werk en dus voordelig, geen cookies, gratis te hosten. Handig met computers? Het sjabloon is gratis.

breedte: 1200
marge: 1.25rem
menuhoogte: 72
ruimte-naast: normaal

invagen-duur: 0.5
invagen-afstand: 32
invagen-na-elkaar: 0.1
font-wachttijd: 1

[stijl]
font-koppen: Syne
font-tekst: Work Sans
thema: zacht
hoeken: rond
ruimte: normaal
invagen: aan

[kleuren]
licht: #F7F5F0
zacht: #ECE7DC
donker: #161B26
primair: #1C2E4A
secundair: #7A2E2E
accent: #C9A45C

[thema licht]
achtergrond: licht
tekst: donker
koppen: donker
accent: primair
knoptekst: licht

[thema zacht]
achtergrond: zacht
tekst: donker
koppen: donker
accent: primair
knoptekst: licht

[thema donker]
achtergrond: donker
tekst: licht
koppen: licht
accent: accent
knoptekst: donker

[thema primair]
achtergrond: primair
tekst: licht
koppen: licht
accent: accent
knoptekst: donker

[thema secundair]
achtergrond: secundair
tekst: licht
koppen: licht
accent: accent
knoptekst: donker

[thema accent]
achtergrond: accent
tekst: donker
koppen: donker
accent: primair
knoptekst: licht

[menu]
- [Werkwijze](./#werkwijze)
- [Wat je ziet](./#onderdelen)
- [Hosting](./#hosting)
- [Zelf maken](./#zelf-maken)
- [Kies je stijl](stijl.html)
- [Laat maken](./#laten-maken){.knop}

[footer]
[rij]
[sectie thema=donker]
[html]
<p style="text-align: center; margin-inline: auto">Site gemaakt met <a href="https://slim.nubbit.nl">Nubbit Slim</a></p>
[/html]
