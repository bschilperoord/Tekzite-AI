# Tekzite AI

Tekzite AI is een lokaal AI-systeem voor Nederlandstalige kennisvragen, met neurale bronselectie, begripsassociaties en relationele afleidingen.

## Download

**V49.5** is beschikbaar voor Windows en Linux. Beide pakketten bevatten de gecompileerde executable, kennisdatabase en getrainde gewichten.

| Platform | Download |
| --- | --- |
| Windows x64 | [ZIP](https://github.com/bschilperoord/Tekzite-AI/releases/download/v49.5.0/Tekzite-AI-V49.5-Windows-x64.zip) |
| Linux x86-64 | [TAR.GZ](https://github.com/bschilperoord/Tekzite-AI/releases/download/v49.5.0/Tekzite-AI-V49.5-Linux-x86_64.tar.gz) |

[Alle releases](https://github.com/bschilperoord/Tekzite-AI/releases)

## Functies

- Offline vragen beantwoorden op de CPU, zonder GPU of cloudservice.
- Lokaal kennisgeheugen met SQLite.
- Neurale bronselectie en relationele afleidingen.
- Online kennis verzamelen via Wikipedia.

## Gebruik

### Windows x64

Pak het volledige ZIP-bestand uit en open PowerShell in de uitgepakte map.

```powershell
.\Tekzite.exe --chat --offline
```

### Linux x86-64

Open een terminal in de map met het gedownloade archief.

```bash
tar -xzf Tekzite-AI-V49.5-Linux-x86_64.tar.gz
cd Tekzite-AI-V49.5-Linux-x86_64
./Tekzite --chat --offline
```

De Linux-versie is gebouwd op Debian 12 (glibc 2.36) en getest op Ubuntu. Compatibiliteit met andere distributies is nog niet bevestigd.

Voor online chat laat je `--offline` weg. Gebruik `--help` voor alle beschikbare opties. Een afzonderlijke Python-installatie of GPU is niet nodig.

Antwoorden kunnen onjuist zijn; controleer belangrijke informatie aan de hand van de bronnen.

## Licentie

Tekzite AI is closed source. Zie [LICENSE](LICENSE). Wikipedia-bijdragen behouden hun eigen licentie, waaronder [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

© 2027 Bas Schilperoord
