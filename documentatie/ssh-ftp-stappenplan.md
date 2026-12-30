# Stappenplan SSH en FTP (persoon 2)

Voer de stappen in volgorde uit zodra de server van persoon 1 bereikbaar is.
Gegevens van de server (uit de documentatie van persoon 1):

- IP-adres: `172.16.0.2` (vast, op ens37 / VMnet2)
- Beheerder: `linuxadmin` (met sudo)

📸 = neem een screenshot voor `screenshots/`. Er mag nooit een wachtwoord of privésleutel op staan.

## 0. Vooraf controleren

De server zit op VMnet2 (host-only). Je test-pc moet dus op de pc staan waar de VM draait: die pc zelf, of een tweede VM op VMnet2. Vanaf een andere fysieke pc is `172.16.0.2` nu niet bereikbaar.

Op de server:

```bash
lsb_release -a      # Ubuntu 26.04
ip -br addr         # ens37 moet 172.16.0.2/24 hebben
```

Op je eigen computer (PowerShell): `ping 172.16.0.2`

## 1. SSH installeren

Op de server, via het VM-scherm:

```bash
sudo apt update
sudo apt install -y openssh-server git
sudo systemctl enable --now ssh
systemctl status ssh
```

Test vanaf je eigen computer:

```powershell
ssh linuxadmin@172.16.0.2
```

Typ de eerste keer `yes` en geef daarna het wachtwoord.
📸 `ssh-wachtwoord.png`: het commando en de prompt van de server.

## 2. Configuratiebestanden op de server zetten

De bestanden moeten eerst in de GitHub-repo staan.

```bash
cd ~
git clone https://github.com/Meto-d/Linux-groepswerk.git
cd Linux-groepswerk/configs
```

## 3. FTP-gebruikers en mappen maken

Doe dit voor stap 4, want de SSH-configuratie gebruikt de groep en de map.

```bash
# Groep voor iedereen die bestanden mag uitwisselen
sudo groupadd lanparty

# Accounts zonder shell. FTP weigert een shell die niet in /etc/shells staat,
# daarom voegen we nologin daar eenmalig aan toe.
grep -qx /usr/sbin/nologin /etc/shells || echo /usr/sbin/nologin | sudo tee -a /etc/shells
sudo useradd -M -d /srv/ftp/lanparty -s /usr/sbin/nologin -G lanparty ftpadmin
sudo useradd -M -d /srv/ftp/lanparty -s /usr/sbin/nologin -G lanparty speler
sudo passwd ftpadmin
sudo passwd speler

# Hoofdmap: eigendom van root, niemand anders mag erin schrijven
sudo mkdir -p /srv/ftp/lanparty/{uitslagen,spelbestanden,uploads}
sudo chown root:root /srv/ftp/lanparty
sudo chmod 755 /srv/ftp/lanparty

# uitslagen en spelbestanden: ftpadmin schrijft, de rest leest
sudo chown ftpadmin:ftpadmin /srv/ftp/lanparty/{uitslagen,spelbestanden}
sudo chmod 755 /srv/ftp/lanparty/{uitslagen,spelbestanden}

# uploads: de hele groep schrijft. De 2 zorgt dat nieuwe bestanden
# automatisch bij de groep lanparty horen.
sudo chown ftpadmin:lanparty /srv/ftp/lanparty/uploads
sudo chmod 2775 /srv/ftp/lanparty/uploads

ls -la /srv/ftp/lanparty
```

📸 `ftp-maprechten.png`: de uitvoer van `ls -la`.

## 4. SSH-banner en SFTP instellen (bonus)

**Laat je huidige SSH-venster open** tot de test hieronder lukt. Zo sluit je jezelf niet buiten.

```bash
sudo cp ssh/10-lanparty.conf /etc/ssh/sshd_config.d/
sudo cp ssh/lanparty-banner.txt /etc/ssh/
sudo sshd -t                  # geen uitvoer = geen fouten
sudo systemctl restart ssh
```

Open een **tweede** venster en log opnieuw in. De banner verschijnt voor de wachtwoordvraag.
📸 `ssh-banner.png`: de banner bij het inloggen.
📸 `ssh-config.png`: `cat /etc/ssh/sshd_config.d/10-lanparty.conf`

## 5. Inloggen met een sleutelpaar (bonus)

Op je eigen computer (PowerShell):

```powershell
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh linuxadmin@172.16.0.2 "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

Bestaat er al een sleutel? Overschrijf die niet en gebruik gewoon de bestaande.

Bewijs dat de sleutel werkt door het wachtwoord uit te schakelen voor deze ene verbinding:

```powershell
ssh -v -o PasswordAuthentication=no linuxadmin@172.16.0.2
```

Zoek in de uitvoer naar `Authenticated to ... using "publickey"`. Had je een passphrase gekozen, dan vraagt SSH die; dat is niet het wachtwoord van de server.
📸 `ssh-sleutel.png`: die regel en de prompt. Toon alleen de **publieke** sleutel (`.pub`), nooit het bestand zonder `.pub`.

## 6. FTP installeren

```bash
sudo apt install -y vsftpd
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.origineel
sudo cp ftp/vsftpd.conf ftp/vsftpd.userlist /etc/
sudo systemctl restart vsftpd
sudo systemctl enable vsftpd
systemctl status vsftpd
```

📸 `ftp-status.png`: `active (running)`.

## 7. Firewall

```bash
sudo ufw status
```

- **inactive**: laat dit zo en spreek met de groep af of jullie de firewall gebruiken. DHCP, de gameserver en monitoring hebben ook poorten nodig.
- **active**:

```bash
sudo ufw allow 22/tcp
sudo ufw allow 21/tcp
sudo ufw allow 40000:40100/tcp
```

## 8. FTP testen met twee accounts (verplicht)

Gebruik FileZilla op je eigen computer: host `172.16.0.2`, poort `21`. FileZilla waarschuwt dat de verbinding niet versleuteld is. Dat klopt: gewone FTP stuurt alles leesbaar door. Gebruik dus geen wachtwoord dat je ook elders gebruikt.

| # | Account | Actie | Verwacht |
|---|---|---|---|
| 1 | ftpadmin | `uitslag.txt` uploaden naar `uitslagen` | lukt |
| 2 | speler | `uitslag.txt` downloaden uit `uitslagen` | lukt |
| 3 | speler | bestand uploaden naar `uitslagen` | geweigerd (553) |
| 4 | speler | `uitslag.txt` verwijderen | geweigerd (550) |
| 5 | speler | `test.txt` uploaden naar `uploads` en terug downloaden | lukt |
| 6 | ftpadmin | `test.txt` in `uploads` overschrijven of verwijderen | lukt |
| 7 | `linuxadmin` | inloggen via FTP | geweigerd (530) |

📸 `ftp-ftpadmin.png` (test 1), `ftp-speler-geweigerd.png` (test 3 en 4), `ftp-speler-upload.png` (test 2 en 5).

## 9. SFTP testen (bonus)

FileZilla: host `sftp://172.16.0.2`, poort `22`, account `speler`. Je ziet dezelfde drie mappen met dezelfde rechten, maar nu versleuteld.

Toon ook dat `speler` geen shell krijgt:

```powershell
ssh speler@172.16.0.2
```

Verwacht: `This service allows sftp connections only.`
📸 `sftp-speler.png` en `sftp-geen-shell.png`.

## 10. Afronden

1. Vul in `documentatie/README.md` de resultaten in en vervang alle `<...>`.
2. Controleer elk screenshot op wachtwoorden en sleutels.
3. Zet je taak in `taken.md` op klaar en laat een groepslid het nakijken.

## Als iets niet werkt

| Probleem | Kijk hier |
|---|---|
| SSH: `Connection refused` | Draait SSH? `systemctl status ssh` |
| SSH of FTP: timeout | IP-adres, VMware-netwerkmodus of firewall |
| SFTP: verbinding sluit meteen | `/srv/ftp/lanparty` moet van root zijn met rechten 755 |
| FTP: `530` bij juist wachtwoord | Staat de naam in `/etc/vsftpd.userlist` en `/usr/sbin/nologin` in `/etc/shells`? |
| FTP: inloggen lukt, mappenlijst niet | Poorten 40000-40100 staan dicht |
| vsftpd start niet | `sudo journalctl -u vsftpd -n 30` |
| ftpadmin kan een upload van speler niet overschrijven | Kan bij uploads via SFTP, omdat sommige programma's eigen rechten meesturen. Verwijderen lukt wel. |

## Terugdraaien

```bash
sudo rm /etc/ssh/sshd_config.d/10-lanparty.conf /etc/ssh/lanparty-banner.txt
sudo systemctl restart ssh
sudo cp /etc/vsftpd.conf.origineel /etc/vsftpd.conf
sudo systemctl restart vsftpd
```
