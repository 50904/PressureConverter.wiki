# Sovelluksen toimintaloggikan suunnittelu
Sovelluksen käyttöliittymä näyttää seuraavalta:



Kuvassa on aikasemman version käyttöliittymä. Tarkoituksena on muuttaa käyttöliittymä niin, että paine voidaan syöttää mihin tahansa tekstikenttään. Kun tekstikenttä lähetetään muokkaamaan, muut tekstikentät asetetaan disabled-tilaan. Kun kenttään on syötetty kelvollinen arvo, aktivoidaan Laske-painike. Laskennan jälkeen Tyhjennä-painike aktivoituu ja laske painike asetetaan disabled-tilaan. Tyhjennä-painikkeen painaminen aseteaan kaikki tekstikentät enabled-tilaan ja painikkeet disabled-tilaan.

"" Käyttöliittymän toimintalogiikka
Seuraavassa kuvassa on suunnitelma siitä, miten käyttöliittymän eri komponentit aktivoituvat: