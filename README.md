# Tekzite AI

Tekzite AI is een lokaal AI-systeem voor Nederlandstalige kennisvragen, met neurale bronselectie, begripsassociaties en relationele afleidingen.

## Download

- [V49.4 Full – Windows x64](https://github.com/bschilperoord/Tekzite-AI/releases/tag/v49.4.0-full): inclusief kennisdatabase en getrainde gewichten.
- [V49.4 Starter – Windows x64](https://github.com/bschilperoord/Tekzite-AI/releases/tag/v49.4.0-starter): startmodel met voorbeeldkennis.

## Functies

- Offline vragen beantwoorden op de CPU, zonder GPU of cloudservice.
- Lokaal kennisgeheugen met SQLite.
- Neurale bronselectie en relationele afleidingen.
- Online kennis verzamelen via Wikipedia.

## Gebruik

Pak voor de Full-editie het volledige ZIP-bestand uit en open PowerShell in de uitgepakte map.

```powershell
.\Tekzite.exe --chat --offline
```

Voor online chat laat je `--offline` weg. Gebruik `--help` voor alle beschikbare opties. De Starter-editie kan rechtstreeks worden geopend.

Antwoorden kunnen onjuist zijn; controleer belangrijke informatie aan de hand van de bronnen.

## Licentie

Tekzite AI is closed source. Zie [LICENSE](LICENSE). Wikipedia-bijdragen behouden hun eigen licentie, waaronder [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

© 2027 Bas Schilperoord
