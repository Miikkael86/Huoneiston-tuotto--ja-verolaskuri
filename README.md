# Vuokrakirja

Yksinkertainen kirjanpito asunto-osakkeiden vuokraukseen. Sillä seurataan vuokria, vastikkeita, lainoja ja kassavirtaa, ja se valmistelee lomakkeen 7H luvut veroilmoitusta varten.

## Käyttö

Avaa `index.html` selaimessa. Asennusta tai palvelinta ei tarvita, ja sivu toimii myös suoraan tiedostona.

- **Kohteet ja lainat:** lisää ensin asunto. Anna vuokra, vesiennakko, eräpäivä, vuokrasuhteen alku ja omistusosuus.
- **Kirjaukset:** vuokrat, vastikkeet, korot, lyhennykset ja muut kulut. Vuokramaksu kuittaa automaattisesti vanhimman avoimen vuokran.
- **Yleiskuva:** kassavirta kohteittain (rivit avautuvat napauttamalla), maksamattomat vuokrat ja tuottoprosentit.
- **Veroilmoitus:** lomakkeen 7H kohdat 2.1–2.5 jokaisesta asunnosta omistusosuuden mukaan. Mukana myös korot tulonhankkimisvelan korkoina ja suuntaa-antava veroarvio.

## Tietojen tallennus

Tiedot tallentuvat vain sen selaimen muistiin, jolla ne kirjataan. Ne eivät lähde mihinkään palvelimelle, eivätkä ne siirry muille laitteille.

- Ota säännöllisesti varmuuskopio painikkeella **Vie varmuuskopio** (JSON-tiedosto).
- Siirrä tiedot toiselle laitteelle tai selaimelle painikkeella **Tuo varmuuskopio**.
- Selaimen historian ja sivustotietojen tyhjentäminen poistaa tiedot. Yksityisessä selausikkunassa tiedot eivät säily.

## Julkaisu GitHub Pagesissa

1. Luo repositorio ja lisää siihen `index.html`.
2. Valitse *Settings → Pages → Deploy from a branch*, haaraksi `main` ja kansioksi `/ (root)`.
3. Sivu toimii osoitteessa `https://<käyttäjänimi>.github.io/<repositorio>/`.

Jokaisen käyttäjän tiedot pysyvät hänen omassa selaimessaan, vaikka sivu on julkinen.

## Huomio

Laskelmat perustuvat Verohallinnon ohjeisiin asunto-osakkeen vuokratulojen verotuksesta. Veroarvio on suuntaa-antava, eikä se ota huomioon muita pääomatuloja. Tarkista luvut aina OmaVerossa ennen ilmoittamista.
