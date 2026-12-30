# Takenlijst

Vervang **Persoon 1/2/3** door jullie namen tijdens de eerste groepsmeeting. Werk status en testbewijs bij zodra een taak klaar is.

| Persoon | Werkpakket | Concrete taken | Documentatie en bewijs | Status |
|---|---|---|---|---|
| Persoon 1 | Serverbasis, netwerk, DHCP en RAID1 | Installeer de Linux-server/VM. Stel hostname en netwerk in. Configureer DHCP en controleer met een testclient of die een correct IP-adres krijgt. Richt de verplichte RAID1-opslag in en controleer die. | Noteer installatie, netwerkplan, DHCP-instellingen en RAID1-configuratie in documentatie/README.md. Voeg testbewijs toe in screenshots/. | In uitvoering |
| Persoon 2 | SSH en FTP | Zodra de Linux-server van persoon 1 klaar en bereikbaar is: configureer SSH en FTP. Test SSH vanaf een andere computer en test FTP met een upload en download. | Noteer configuratie en testresultaten in documentatie/README.md. Voeg testbewijs toe in screenshots/. | Te doen |
| Persoon 3 | Gameserver en monitoring | Zodra de Linux-server van persoon 1 klaar en bereikbaar is: installeer de gekozen gameserver en monitoring. Test of een client kan verbinden en of serverstatus en metrieken zichtbaar zijn. | Noteer installatie, poorten en tests in documentatie/README.md. Voeg testbewijs toe in screenshots/. | Te doen |

## Volgorde en afhankelijkheden

1. Persoon 1 maakt eerst de basisserver klaar: Linux geïnstalleerd, RAID1-opslag ingericht, netwerk ingesteld en DHCP werkend.
2. Daarna werken persoon 2 en persoon 3 parallel. Persoon 3 hoeft niet te wachten op SSH of FTP van persoon 2; zolang nodig kan die via de console van de VM werken.
3. Als alle onderdelen klaar zijn, testen jullie samen of de services tegelijk werken en of een client DHCP, SSH, FTP, de gameserver en monitoring kan gebruiken.

## Samen afronden

- Laat iedere persoon het eigen onderdeel documenteren, testen en door iemand anders nakijken.
- Schrijf samen de eindtest en conclusie.
- Zet nooit wachtwoorden, tokens of privésleutels in deze repository.
