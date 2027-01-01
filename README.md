# Tekzite AI

**V49.4 · Nederlands · Offline vragen beantwoorden · CPU**

Tekzite beantwoordt Nederlandstalige vragen met lokaal opgeslagen kennis. Het systeem kan laten zien welke bronzinnen samen een conclusie ondersteunen.

## Een vraag aan Tekzite

> Is ijzererts een gesteente?

**Ja.** Tekzite vond in deze test twee stappen in afzonderlijke artikelen.

1. [IJzererts](https://nl.wikipedia.org/w/index.php?oldid=70779621) is een soort ertsgesteente.
2. [Ertsgesteente](https://nl.wikipedia.org/w/index.php?oldid=72118228) valt onder gesteente.

Het voorbeeld vat de uitvoer samen. De twee bronbeschrijvingen zijn bewerkt en ingekort uit de Nederlandstalige Wikipedia, door Wikipedia-bijdragers, onder [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Hoe het werkt

- **Bronkeuze** — Een lokaal getraind model selecteert relevante zinnen uit het geheugen.
- **Associaties** — Het begripsmodel rangschikt verwante termen. Een sterke associatie is op zichzelf geen bewijs.
- **Afleidingen** — Tekzite volgt opgeslagen relaties en toont de bronnen bij de stappen. Bij onvoldoende informatie kan het aangeven dat het antwoord onbekend is.

De geteste versie bevat 16.783 begrippen met elk 64 dimensies. De chat kan zonder internet en zonder GPU draaien. Nieuwe Wikipedia-artikelen ophalen vereist een internetverbinding.

## Wat de vergelijking meet

Bij 44 van de 64 afzonderlijke testparen kwamen beide begrippen in beide modellen voor. De tabel laat zien hoe hoog het verwachte verwante begrip eindigde tussen de kandidaten.

| Model | Top 4 | Top 10 | Top 100 | Mediane rang ↓ |
| --- | ---: | ---: | ---: | ---: |
| V49.3 | 4 | 6 | 14 | 1.144,5 |
| V49.4 | 4 | 6 | 16 | 622 |

Deze kleine vergelijking meet de rangschikking van begrippen. De feitelijke juistheid van antwoorden is hiermee niet vastgesteld. Bronnen kunnen fouten bevatten.

## Beschikbaarheid

Tekzite AI is closed source. Deze repository bevat openbare documentatie. Er is hier geen installatiepakket beschikbaar. De broncode, modellen en kennisdatabase blijven privé.

[Licentie en rechten van derden](LICENSE) · © 2027 Bas Schilperoord
