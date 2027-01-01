# Tekzite AI

Tekzite AI is een lokaal AI-systeem voor Nederlandstalige kennisvragen, met neurale bronselectie, begripsassociaties en relationele afleidingen.

## Download

**V49.6** is beschikbaar voor Windows en Linux. Beide pakketten bevatten de gecompileerde executable, kennisdatabase en getrainde gewichten. Dezelfde modelgewichten en kennisdatabase worden op beide platformen meegeleverd.

| Platform | Download |
| --- | --- |
| Windows x64 | [ZIP](https://github.com/bschilperoord/Tekzite-AI/releases/download/v49.6.0/Tekzite-AI-V49.6-Windows-x64.zip) |
| Linux x86-64 | [TAR.GZ](https://github.com/bschilperoord/Tekzite-AI/releases/download/v49.6.0/Tekzite-AI-V49.6-Linux-x86_64.tar.gz) |

[Bekijk release V49.6](https://github.com/bschilperoord/Tekzite-AI/releases/tag/v49.6.0) · [Alle releases](https://github.com/bschilperoord/Tekzite-AI/releases)

## Nieuw in V49.6

- Automatische detectie van vertrouwde TLS-certificaten op Windows en Linux voor HTTPS-verzoeken naar Wikipedia.
- Op Linux is het handmatig instellen van `SSL_CERT_FILE` normaal gesproken niet meer nodig.
- Expliciet ingestelde `SSL_CERT_FILE` en `SSL_CERT_DIR` worden gerespecteerd.
- Certificaat- en hostnaamverificatie blijven ingeschakeld.
- De bestaande V49.4-modelgewichten en SQLite-kennisdatabase zijn behouden. Opnieuw trainen is niet nodig.

## Functies

- Offline vragen beantwoorden op de CPU, zonder GPU of cloudservice.
- Lokaal kennisgeheugen met SQLite.
- Neurale bronselectie en relationele afleidingen.
- Online kennis verzamelen via Wikipedia, met bronvermelding.

## Gebruik

Pak altijd het volledige archief uit. Laat de meegeleverde model- en gegevensbestanden bij de executable staan.

### Windows x64

Pak het ZIP-bestand uit en open PowerShell in de uitgepakte map.

```powershell
.\Tekzite.exe --chat
```

Offline gebruiken:

```powershell
.\Tekzite.exe --chat --offline
```

### Linux x86-64

Open een terminal in de map met het gedownloade archief.

```bash
tar -xzf Tekzite-AI-V49.6-Linux-x86_64.tar.gz
cd Tekzite-AI-V49.6-Linux-x86_64
./Tekzite --chat
```

Offline gebruiken:

```bash
./Tekzite --chat --offline
```

De Linux-build is bedoeld voor moderne x86-64-distributies met glibc 2.38 of nieuwer. Compatibiliteit met alle distributies is niet bevestigd.

### Aanvullende informatie

- Gebruik `--help` voor alle beschikbare opties en `--zelftest` voor de ingebouwde zelftest.
- Een afzonderlijke Python-installatie of GPU is niet nodig.
- De Linux-build heeft alle 441 ingebouwde zelftests doorstaan; de online Wikipedia-verbinding is eveneens getest. De Windows-binary is niet onafhankelijk op een Windows-systeem getest.
- Antwoorden kunnen onjuist zijn; controleer belangrijke informatie aan de hand van de bronnen.

## SHA-256

Controleer desgewenst de integriteit van de gedownloade bestanden.

| Bestand | SHA-256 |
| --- | --- |
| Windows ZIP | `4ec80e894c05655cad40817792335786616724a340af416f287766d242fe6926` |
| Linux TAR.GZ | `dda01d3c381a83af37f784f3e3b627056ce4327baf4ae728b492d6152f065c6b` |

## Licentie

Tekzite AI is closed source. Zie [LICENSE](LICENSE). Wikipedia-bijdragen behouden hun eigen licentie, waaronder [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

© 2027 Bas Schilperoord
