# Voltdeck

**De batterij van al je draadloze apparaten, in één oogopslag.** Voltdeck toont het niveau van je
muis, toetsenbord, headset, oordopjes en controllers in het Windows-systeemvak, waarschuwt op tijd
en houdt een eerlijke geschiedenis bij. Gemaakt door **KA Development**.

English: [README.en.md](README.en.md)

![Voltdeck-overzicht met voorbeeldapparaten](screenshots/overzicht-nl.png)

<p>
  <img src="screenshots/paneel-nl.png" alt="Snelpaneel bij de taakbalk" width="384">
  <img src="screenshots/apparaat-nl.png" alt="Apparaatdetails met geschiedenis" width="440">
</p>

<sub>Screenshots uit de demomodus van de app.</sub>

## Downloaden

Download de nieuwste `Voltdeck_x.y.z_x64-setup.exe` bij
[Releases](https://github.com/KA-Development-NL/voltdeck-public/releases/latest).

- Windows 10 of 11, 64-bit (x64). Getest op Windows 11; Windows 10 en ARM64 zijn nog niet getest. WebView2 hoort bij Windows 11 en wordt op Windows 10 zo nodig
  door de installer opgehaald.
- Installeert alleen voor jouw gebruikersaccount; geen beheerdersrechten nodig.
- Windows SmartScreen kan de eerste keer waarschuwen omdat Voltdeck nieuw is. Download Voltdeck
  alleen hier en controleer de checksum:

```powershell
Get-FileHash .\Voltdeck_1.0.0_x64-setup.exe -Algorithm SHA256
```

Vergelijk de uitkomst met `SHA256SUMS.txt` bij dezelfde release.

## Wat het doet

- Batterijniveaus in het systeemvak: één pictogram of één per apparaat, in vijf stijlen, met per apparaat een eigen pictogram (bijvoorbeeld een toetsenbordje met een batterijtje).
- Een snelpaneel bij de taakbalk, een minidashboard met sneltoets en bureaubladwidgets.
- Meldingen bij laag en kritiek, zonder herhalingen, met stille uren en een gamemodus.
- Geschiedenis met grafieken, inzichten (wanneer is het leeg?) en "Klaar om te gamen/werken".
- **Eerlijk:** je ziet altijd of een waarde exact, grof, geschat of laatst bekend is.

Welke apparaten werken, en hoe dat is vastgesteld, staat in de app onder **Compatibiliteit** en in
[COMPATIBILITY.md](COMPATIBILITY.md).
Mist jouw apparaat? [Vraag het aan](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=device_request.yml).

## Updates

Voltdeck kan zelf controleren op updates (instelbaar). Een update wordt alleen geïnstalleerd als
hij ondertekend is door KA Development. Standaard installeer je een update zelf met één klik; wil je
dat Voltdeck het voortaan zelf doet, zet dan **Updates automatisch installeren** aan.

## Privacy

Geen account, geen tracking, geen advertenties. Alles blijft op je pc. De enige
netwerkverbinding is de optionele updatecontrole bij deze repository.

## Hulp en meldingen

- [Probleem melden](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=bug_report.yml)
  (voeg zo mogelijk de diagnose-export uit Help › Diagnose toe; die bevat geen serienummers of je
  gebruikersnaam).
- [Idee voorstellen](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=feature_request.yml)
- Beveiligingsprobleem: zie [SECURITY.md](SECURITY.md).

Wat er per versie veranderd is: [CHANGELOG.md](CHANGELOG.md).

---

De broncode van Voltdeck is niet openbaar. Deze repository bevat alleen informatie en releases.
Merk- en productnamen zijn handelsmerken van hun eigenaren; Voltdeck is niet aan hen verbonden.

© 2026 KA Development. Alle rechten voorbehouden.
