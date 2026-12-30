# Documentatie Linux-server

Gebruik voor elke service hetzelfde format: doel, installatie, configuratie, gebruikte commando's, test, resultaat en eventuele problemen. Noteer pas definitieve instellingen nadat ze op de server zijn getest.

## Installatie server
- Distributie: Ubuntu Server 26.04.1 LTS.
- Virtualisatie: VMware Workstation.
- Hostname: linuxgroepszerk.
- Beheeraccount: linuxadmin (geen wachtwoord in deze repository).

## Netwerk en DHCP

### Netwerkplan
| Interface | VMware-netwerk | Adres | Doel |
|---|---|---|---|
| ens33 | NAT | 192.168.106.158/24 (via DHCP) | Internettoegang voor de server |
| ens37 | VMnet2, host-only | 172.16.0.2/24 (statisch) | Afzonderlijk netwerk voor de DHCP-test |

VMnet2 is een geïsoleerd host-only netwerk. Er is daarom geen default gateway op ens37.

### DHCP-server
- Software: Kea DHCPv4 (kea-dhcp4-server).
- Configuratiebestand: /etc/kea/kea-dhcp4.conf.
- Luisterinterface: ens37.
- Subnet: 172.16.0.0/24.
- DHCP-pool: 172.16.0.100 - 172.16.0.200.
- Lease-duur: 3600 seconden (1 uur).
- De service is gecontroleerd met systemctl status kea-dhcp4-server en staat active (running).

### Test met client
Een Windows-testclient op VMnet2 kreeg via DHCP:
- IPv4-adres: 172.16.0.101/24.
- DHCP-server: 172.16.0.2.
- Default gateway op VMnet2: leeg, passend bij het geïsoleerde netwerk.

Resultaat: de client kreeg een lease binnen de ingestelde pool. DNS-instellingen zijn voor deze test niet gevalideerd.

## SSH
> Status: voorbereid, nog te testen op de server. Alle stappen staan in [ssh-ftp-stappenplan.md](ssh-ftp-stappenplan.md).

**Doel:** de server veilig op afstand beheren.

**Installatie:** `sudo apt install openssh-server`

**Configuratie:** [`configs/ssh/10-lanparty.conf`](../configs/ssh/10-lanparty.conf), op de server in `/etc/ssh/sshd_config.d/`.

| Instelling | Waarom |
|---|---|
| `PasswordAuthentication yes` | Inloggen met gebruikersnaam en wachtwoord is verplicht in de opdracht |
| `PubkeyAuthentication yes` | Inloggen met een sleutelpaar (bonus) |
| `PermitRootLogin no` | Root kan niet rechtstreeks inloggen; beheer gebeurt met sudo |
| `Banner` | Toont een waarschuwing voor het inloggen (bonus) |
| `Match Group lanparty` | FTP-gebruikers krijgen alleen SFTP in de FTP-map, geen shell |

**Test** (vanaf `<naam endpoint>`, IP `<endpoint-ip>`, naar `172.16.0.2`):

| Test | Verwacht | Resultaat | Bewijs |
|---|---|---|---|
| Inloggen met wachtwoord | lukt | `<invullen>` | `ssh-wachtwoord.png` |
| Banner bij het inloggen | zichtbaar | `<invullen>` | `ssh-banner.png` |
| Inloggen met sleutel, wachtwoord uitgeschakeld | lukt | `<invullen>` | `ssh-sleutel.png` |

**Problemen en oplossingen:** `<invullen>`

## FTP
> Status: voorbereid, nog te testen op de server. Alle stappen staan in [ssh-ftp-stappenplan.md](ssh-ftp-stappenplan.md).

**Doel:** bestanden uitwisselen tussen endpoints, bijvoorbeeld de uitslagen van de wedstrijden.

**Installatie:** `sudo apt install vsftpd`

**Configuratie:** [`configs/ftp/vsftpd.conf`](../configs/ftp/vsftpd.conf) en [`configs/ftp/vsftpd.userlist`](../configs/ftp/vsftpd.userlist), op de server in `/etc/`. Anoniem inloggen staat uit, alleen accounts in de userlist mogen binnen en niemand kan buiten de FTP-map.

**Mappenstructuur** in `/srv/ftp/lanparty`:

| Map | Inhoud | `ftpadmin` (organisator) | `speler` (deelnemer) | Rechten |
|---|---|---|---|---|
| `uitslagen` | Uitslagen van wedstrijden | lezen + wijzigen | alleen lezen | `755 ftpadmin:ftpadmin` |
| `spelbestanden` | Installatiebestanden, maps en mods | lezen + wijzigen | alleen lezen | `755 ftpadmin:ftpadmin` |
| `uploads` | Bestanden van deelnemers | lezen + wijzigen | lezen + wijzigen | `2775 ftpadmin:lanparty` |

**Poorten:** 21/tcp, 40000-40100/tcp (passieve modus) en 22/tcp voor SFTP.

**Test:**

| Test | Verwacht | Resultaat | Bewijs |
|---|---|---|---|
| `ftpadmin` uploadt naar `uitslagen` | lukt | `<invullen>` | `ftp-ftpadmin.png` |
| `speler` downloadt uit `uitslagen` | lukt | `<invullen>` | `ftp-speler-upload.png` |
| `speler` uploadt naar of verwijdert uit `uitslagen` | geweigerd | `<invullen>` | `ftp-speler-geweigerd.png` |
| `speler` uploadt naar `uploads` en downloadt terug | lukt | `<invullen>` | `ftp-speler-upload.png` |
| `speler` gebruikt SFTP (bonus) | lukt | `<invullen>` | `sftp-speler.png` |
| `speler` probeert een SSH-shell | geweigerd | `<invullen>` | `sftp-geen-shell.png` |

**Problemen en oplossingen:** `<invullen>`

**Beveiliging:** gewone FTP is niet versleuteld. SFTP geeft dezelfde mappen en rechten via een versleutelde verbinding.

### Voorbereidende test van SSH en FTP op een oefen-VM

> Uitgevoerd op 30 december 2026 op een aparte Ubuntu Server 26.04.1-VM (`linuxoefen`, `192.168.79.139`), met dezelfde configuratiebestanden uit `configs/`. Dit is niet de groepsserver: daar moeten de tests nog uitgevoerd worden.

| Test | Resultaat | Bewijs |
|---|---|---|
| SSH: inloggen met wachtwoord, banner zichtbaar | gelukt | [bekijk](../screenshots/oefen-vm/ssh-banner-wachtwoord.png) |
| SSH: inloggen met sleutelpaar, wachtwoord uitgeschakeld | gelukt | [bekijk](../screenshots/oefen-vm/ssh-sleutel.png) |
| SSH: `speler` krijgt geen shell | geweigerd, zoals verwacht | [bekijk](../screenshots/oefen-vm/sftp-geen-shell.png) |
| FTP: mappen en rechten | correct | [bekijk](../screenshots/oefen-vm/ftp-maprechten.png) |
| FTP: `vsftpd` actief | gelukt | [bekijk](../screenshots/oefen-vm/ftp-status.png) |
| FTP: `ftpadmin` uploadt naar `uitslagen` | gelukt | [bekijk](../screenshots/oefen-vm/ftp-ftpadmin-upload.png) |
| FTP: `speler` uploadt naar `uitslagen` | geweigerd (553), zoals verwacht | [bekijk](../screenshots/oefen-vm/ftp-speler-upload-geweigerd.png) |
| FTP: `speler` downloadt uit `uitslagen` | gelukt | [bekijk](../screenshots/oefen-vm/ftp-speler-upload-geweigerd.png) |
| FTP: `speler` verwijdert uit `uitslagen` | geweigerd (550), zoals verwacht | [bekijk](../screenshots/oefen-vm/ftp-speler-verwijderen-geweigerd.png) |
| FTP: `speler` uploadt naar `uploads` | gelukt | geen screenshot |

**Probleem tijdens het oefenen:** na een snapshot van de draaiende VM reageerde die niet meer (`irq 19: nobody cared`, netwerkkaart `e1000`). Oplossing: de VM resetten. Neem snapshots daarom met de VM uitgeschakeld.

## Gameserver
Vul hier gekozen game, installatie, poorten en verbindingstest in.

## Monitoring
Vul hier de monitoringtool, installatie, getoonde metrieken en test in.

## Eindtest
Noteer wie de volledige test uitvoerde, wanneer en met welk resultaat.
