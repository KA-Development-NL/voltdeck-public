# Compatibiliteit

[English](COMPATIBILITY.en.md)

Welke apparaten Voltdeck herkent en hoe zeker dat is. Deze lijst wordt gemaakt uit dezelfde database die in de app zit.

Bijgewerkt: 2026-12-18 · 44 apparaten

## Wat de statussen betekenen

- **Getest op hardware**: Door KA Development getest met het echte apparaat.
- **Geïmplementeerd**: De code is er en getest met protocolgegevens, maar nog niet op precies dit model.
- **Protocol ondersteund**: Gebruikt een standaard batterijmelding van Windows of Bluetooth die dit model bekend staat te sturen.
- **Experimenteel**: Werkt in sommige opstellingen. Zet experimentele bronnen aan in Instellingen om het te proberen.
- **Gepland**: Staat op de lijst, nog niet ondersteund.
- **Niet ondersteund**: Dit apparaat deelt zijn batterijniveau niet met Windows.

## Getest op hardware (4)

| Merk | Apparaat | Soort | Verbinding | Batterij | Beperkingen |
|---|---|---|---|---|---|
| Anker soundcore | Anker soundcore P30i | Oordopjes | Bluetooth | exact percentage | Windows meldt één waarde voor beide oordopjes (handsfreeprofiel). Aparte niveaus voor links, rechts en de case vragen om het eigen app-protocol van Anker, dat Voltdeck niet gebruikt. |
| ASTRO Gaming | ASTRO A50 Wireless (Gen 4) | Headset | Draadloze ontvanger | exact percentage | Het basisstation moet in pc-modus staan. In consolemodus verschijnt het als 9886:002B zonder data-interface. |
| BlueBuilt | BlueBuilt Mouse (Bluetooth) | Muis | Bluetooth LE, Draadloze ontvanger | exact percentage | Het batterijniveau is alleen via Bluetooth beschikbaar. Via de 2,4GHz-ontvanger (145F:034D) niet; die ontvanger gebruikt een ongedocumenteerd protocol. |
| Generic | X98 BT5.0 tri-mode keyboard | Toetsenbord | Bluetooth LE, Draadloze ontvanger | exact percentage | Het batterijniveau is alleen via Bluetooth beschikbaar, niet via de 2,4GHz-ontvanger. |

## Geïmplementeerd (11)

| Merk | Apparaat | Soort | Verbinding | Batterij | Beperkingen |
|---|---|---|---|---|---|
| ASTRO Gaming | Logitech G ASTRO A50 (Gen 5) | Headset | Draadloze ontvanger | exact percentage | – |
| Logitech | Logitech Bolt devices | Overig | Draadloze ontvanger | exact percentage | Tot zes gekoppelde apparaten per ontvanger. |
| Logitech | Logitech G LIGHTSPEED devices | Overig | Draadloze ontvanger | exact percentage | Muizen, toetsenborden en headsets met HID++ 2.0-batterijfuncties (0x1004, 0x1000 of 0x1001). Apparaten die alleen een spanning melden, worden als schatting getoond. De apparaatnaam komt van het apparaat zelf. |
| Logitech | Logitech Unifying devices | Overig | Draadloze ontvanger | exact percentage | HID++ 2.0-apparaten. Heel oude HID++ 1.0-apparaten worden nog niet uitgelezen. |
| Microsoft | Xbox Elite Wireless Controller Series 2 | Controller | USB, Draadloze ontvanger, Bluetooth LE | exact percentage | – |
| Microsoft | Xbox Wireless Controller | Controller | USB, Draadloze ontvanger, Bluetooth LE | exact percentage | Gebruikt Windows.Gaming.Input. Als Windows geen capaciteit doorgeeft, valt Voltdeck terug op de XInput-niveaus. |
| Sony | Sony DualSense Edge Wireless Controller | Controller | USB, Bluetooth | grove stappen | Stappen van 10%, getoond als schatting. |
| Sony | Sony DualSense Wireless Controller | Controller | USB, Bluetooth | grove stappen | De controller meldt in stappen van 10%; Voltdeck toont die als schatting (≈). Via Bluetooth verschijnt de volledige melding pas nadat Windows of een andere app daarom heeft gevraagd. |
| Sony | Sony DualShock 4 | Controller | USB, Bluetooth, Draadloze ontvanger | grove stappen | Stappen van 10%, getoond als schatting. |
| SteelSeries | SteelSeries Arctis 7 | Headset | Draadloze ontvanger | exact percentage | Inclusief de varianten Arctis 7 (2019) en Arctis Pro Wireless (2019) met hetzelfde protocol. De laadstatus wordt niet gemeld. |
| SteelSeries | SteelSeries Arctis Nova Pro Wireless | Headset | Draadloze ontvanger | grove stappen | Het basisstation meldt acht stappen; Voltdeck toont het niveau, geen percentage. |

## Protocol ondersteund (4)

| Merk | Apparaat | Soort | Verbinding | Batterij | Beperkingen |
|---|---|---|---|---|---|
| Generic | Bluetooth headset or earbuds (hands-free battery) | Headset | Bluetooth | exact percentage | Windows ontvangt via het handsfreeprofiel één waarde voor het hele apparaat, meestal in stappen van 10%. Aparte niveaus voor links, rechts en de case zijn zo niet beschikbaar. |
| Generic | Bluetooth LE device with Battery Service | Overig | Bluetooth LE | exact percentage | Werkt voor gekoppelde apparaten met de standaard Battery Service (0x180F). Windows leest de waarde, dus Voltdeck maakt het apparaat nooit wakker. De laadstatus maakt geen deel uit van deze service. |
| Generic | Laptop battery | Laptop | Ingebouwd | exact percentage | Alleen zichtbaar als dit in Instellingen aanstaat. ‘Aangesloten, laadt niet op’ verschijnt als er een laadlimiet actief is. |
| Generic | XInput controller | Controller | USB, Draadloze ontvanger, Bluetooth LE | grove stappen | XInput meldt alleen leeg, laag, gemiddeld of vol. Voltdeck toont dat niveau en verzint nooit een percentage. |

## Experimenteel (13)

| Merk | Apparaat | Soort | Verbinding | Batterij | Beperkingen |
|---|---|---|---|---|---|
| HyperX | HyperX Cloud Flight | Headset | Draadloze ontvanger | geschat uit spanning | De headset meldt een spanning; Voltdeck toont een schatting (≈). |
| Nintendo | Nintendo Joy-Con | Controller | Bluetooth | grove stappen | Net als de Pro Controller: alleen luisteren. |
| Nintendo | Nintendo Switch Pro Controller | Controller | USB, Bluetooth | grove stappen | Voltdeck luistert alleen. Het niveau verschijnt als een andere app (bijvoorbeeld Steam) de controller in de volledige meldingsmodus heeft gezet; Voltdeck stuurt de controller geen opdrachten. |
| Razer | Razer Basilisk Ultimate | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer Basilisk V3 Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer DeathAdder V2 Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer DeathAdder V3 Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer DeathAdder V4 Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer Naga Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer Viper Ultimate | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer Viper V2 Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer Viper V3 Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |
| Razer | Razer Viper V4 Pro | Muis | USB, Draadloze ontvanger | exact percentage | Experimenteel: de transactie-ID verschilt per generatie en wordt op volgorde geprobeerd. Razer Synapse kan eerder antwoorden; dan probeert Voltdeck het later gewoon opnieuw. |

## Gepland (9)

| Merk | Apparaat | Soort | Verbinding | Batterij | Beperkingen |
|---|---|---|---|---|---|
| Apple | Apple AirPods | Oordopjes | Bluetooth | grove stappen | Aparte niveaus voor links, rechts en de case komen uit Bluetooth-signalen in de buurt, die ook van de AirPods van anderen kunnen komen. Gepland als functie die je zelf aanzet. |
| Apple | Apple Magic Keyboard | Toetsenbord | Bluetooth | exact percentage | – |
| Apple | Apple Magic Mouse | Muis | Bluetooth | exact percentage | Heeft op Windows meestal een driver van derden nodig. |
| Apple | Apple Magic Trackpad | Trackpad | Bluetooth | exact percentage | – |
| Corsair | Corsair VOID WIRELESS v2 | Headset | Draadloze ontvanger | exact percentage | Heeft een extra wekopdracht nodig voordat hij antwoordt; wordt onderzocht. |
| HyperX | HyperX Cloud Alpha Wireless | Headset | Draadloze ontvanger | exact percentage | – |
| HyperX | HyperX Cloud II Wireless | Headset | Draadloze ontvanger | exact percentage | – |
| Logitech | Logitech G PRO X 2 LIGHTSPEED | Headset | Draadloze ontvanger, Bluetooth | exact percentage | Gebruikt een nieuwer protocol dan andere Logitech-apparaten. |
| SteelSeries | SteelSeries Arctis 9 | Headset | Draadloze ontvanger, Bluetooth | grove stappen | – |

## Niet ondersteund (3)

| Merk | Apparaat | Soort | Verbinding | Batterij | Beperkingen |
|---|---|---|---|---|---|
| 8BitDo | 8BitDo controllers in D-input mode | Controller | Draadloze ontvanger, Bluetooth | geen batterijmelding | Geen gedocumenteerd batterijprotocol in D-input-modus. Zet de controller in X-input-modus om het niveau via XInput te zien. |
| Trust | 2.4 GHz receiver 145F:034D (BlueBuilt/Trust) | Overig | Draadloze ontvanger | geen batterijmelding | Geen openbaar protocol voor het batterijniveau. Koppel de muis via Bluetooth om de batterij te zien. |
| Xenta | 2.4 GHz receiver 1D57:FA60 | Overig | Draadloze ontvanger | geen batterijmelding | Geen openbaar protocol voor het batterijniveau. Gebruik het apparaat via Bluetooth om de batterij te zien. |

Staat je apparaat er niet bij? Vraag het aan via een [apparaatverzoek](https://github.com/KA-Development-NL/voltdeck-public/issues/new?template=device_request.yml).
