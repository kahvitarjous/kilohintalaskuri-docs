# Menetelmä

## Laskukaava

```
kilohinta (€/kg) = hinta (€) × 1000 / (paino grammoina × pakkausten määrä)
```

Esimerkki pelkillä painoilla: jos kahden pakkauksen hinta on sama, 450 gramman
pakkauksen kilohinta on korkeampi kuin 500 gramman pakkauksen, koska sama
hinta jaetaan pienemmällä painolla. Suhde on 500/450 ≈ 1,111 eli noin 11,1 %
korkeampi kilohinta — tämä on niin sanottu nimittäjävaikutus: pakkaus
pienenee, mutta hinta ei välttämättä laske samassa suhteessa.

## Syötteet

| Kenttä | Muoto | Huomio |
| --- | --- | --- |
| Hinta | euroa, desimaalipilkku tai -piste | esim. `9,99` tai `9.99` |
| Paino | grammaa | pakkauksen nettopaino |
| Määrä | kokonaisluku, oletus 1 | monipakkauksissa pakkausten lukumäärä |

## Pyöristys ja näyttö

- Tulos näytetään kahden desimaalin tarkkuudella (€/kg).
- Vertailussa järjestys määräytyy pyöristämättömän arvon mukaan, jotta
  tasatilanteet eivät synny pelkästä pyöristyksestä.
- Suomalainen desimaalipilkku hyväksytään syötteessä ja sitä käytetään
  näytössä.

## Reunatapaukset

- Nolla tai negatiivinen paino ei tuota tulosta — jako nollalla estetään.
- Tyhjä tai ei-numeerinen syöte palauttaa tyhjän tuloksen, ei virhettä.
- Pakkausten määrä alle 1 käsitellään virheellisenä syötteenä.
- Laskuri ei hae hintoja verkosta; käyttäjä syöttää hinnan itse, joten
  tulos on aina yhtä ajantasainen kuin syötetty hinta.

## Mitä menetelmä ei tee

- Se ei arvioi kahvin laatua, makua tai paahtoastetta.
- Se ei sisällä pantteja, toimituskuluja tai kanta-asiakashintoja, ellei
  käyttäjä sisällytä niitä syöttämäänsä hintaan.
- Se ei ennusta tulevia hintoja. Hintahistorian lähde on kuvattu sivulla
  [Datalähteet](data-sources.md).

Käytännön laskuri: https://kahvitarjous.com/kahvin-kilohinta/
