# Tekzite AI

Tekzite AI is een lokaal AI-systeem voor Nederlandstalige kennisvragen, met neurale bronselectie, begripsassociaties en relationele afleidingen.

## Download

[Download Tekzite AI voor Windows x64](https://github.com/bschilperoord/Tekzite-AI/releases/latest), inclusief kennisdatabase en getrainde gewichten.

## Functies

- Offline vragen beantwoorden op de CPU, zonder GPU of cloudservice.
- Lokaal kennisgeheugen met SQLite.
- Neurale bronselectie en relationele afleidingen.
- Online kennis verzamelen via Wikipedia.

## Gebruik

Pak het volledige ZIP-bestand uit en open PowerShell in de uitgepakte map.

```powershell
.\Tekzite.exe --chat --offline
```

Voor online chat laat je `--offline` weg. Gebruik `--help` voor alle beschikbare opties.

Antwoorden kunnen onjuist zijn; controleer belangrijke informatie aan de hand van de bronnen.

## Licentie

Tekzite AI is closed source. Zie [LICENSE](LICENSE). Wikipedia-bijdragen behouden hun eigen licentie, waaronder [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

© 2027 Bas Schilperoord
