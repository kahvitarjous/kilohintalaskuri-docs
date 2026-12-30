# Upotus omalle sivulle

Kilohintalaskurin voi upottaa ilmaiseksi omalle verkkosivulle, esimerkiksi
blogiin tai ruokasivustolle, jossa lukijat vertailevat pakkauskokoja.

## Upotuskoodi

```html
<iframe
  src="https://kahvitarjous.com/upota/kilohintalaskuri/"
  title="Kahvin kilohintalaskuri — Kahvi Tarjous"
  width="100%"
  height="520"
  loading="lazy"
  style="border:0;max-width:640px">
</iframe>
```

## Käyttöehdot lyhyesti

- Upotus on ilmainen. Maksullista versiota ei ole.
- Laskurin oma lähdemerkintä (Kahvi Tarjous) pidetään näkyvissä — sitä ei
  saa piilottaa CSS:llä tai rajaamalla iframea.
- Laskuria ei saa esittää oman sivuston omana työkaluna.
- Upotussivu ei aseta mainosevästeitä eikä kerää käyttäjätietoja
  laskemista varten; syötteet käsitellään selaimessa.

## Vinkkejä sijoitteluun

- Korkeus 520 px riittää tyypillisessä artikkelileveydessä; kapealla
  mobiilinäkymällä korkeutta voi kasvattaa.
- `loading="lazy"` pitää sivun nopeana, kun laskuri on artikkelin
  alaosassa.
- Jos iframe ei sovi alustaasi, linkitä suoraan laskuriin:
  https://kahvitarjous.com/kahvin-kilohinta/

## Ongelmatilanteet

Jos upotus näyttää tyhjältä, tarkista että sivustosi
Content-Security-Policy sallii `frame-src https://kahvitarjous.com`.
Apua: support@kahvitarjous.com
