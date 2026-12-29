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
Vul hier installatie, veilige configuratie en verbindingstest in.

## FTP
Vul hier gekozen FTP-server, configuratie en upload/downloadtest in.

## Gameserver
Vul hier gekozen game, installatie, poorten en verbindingstest in.

## Monitoring
Vul hier de monitoringtool, installatie, getoonde metrieken en test in.

## Eindtest
Noteer wie de volledige test uitvoerde, wanneer en met welk resultaat.
