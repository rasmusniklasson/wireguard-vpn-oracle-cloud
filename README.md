# Egen VPN i USA med WireGuard och Oracle Cloud

En Windows-dator i Sverige ansluter via WireGuard till en Ubuntu-server i Phoenix. När tunneln aktiverades visade ett IPv4-test på Windows samma publika adress som servern i Oracle Cloud. Det var så jag kontrollerade att trafiken gick via USA.

## Så går trafiken

```mermaid
flowchart LR
    W[Windows] -->|WireGuard över UDP 51820| U[Ubuntu i Phoenix]
    U -->|IPv4 med NAT| I[Internet]
```

Servern använder `wg0` för tunneln och `ens3` för trafik mot internet. WireGuard autentiserar datorn med dess publika nyckel. Ubuntu vidarebefordrar paketen och översätter klientens tunneladress med `MASQUERADE`. För en webbtjänst ser anslutningen då ut att komma från serverns publika IPv4-adress.

## Miljön jag använde

| Del | Inställning |
| --- | --- |
| Molnserver | Oracle Cloud, US West (Phoenix), VM.Standard.E2.1.Micro |
| Operativsystem | Ubuntu 24.04 LTS |
| Administration | SSH från Windows PowerShell |
| Tunneladresser | Server `10.66.66.1/24`, klient `10.66.66.2/32` |
| Klient | WireGuard för Windows, DNS `1.1.1.1` |

## Återskapa labbet

1. Skapa en Ubuntu-instans med ett publikt subnät, en publik IPv4-adress och en standardrutt till en internetgateway. Tillåt inkommande UDP till destinationsport `51820` i subnätets säkerhetslista. För SSH kan TCP `22` begränsas till din egen publika IP-adress med prefix `/32`.
2. Anslut med SSH och installera WireGuard på Ubuntu. Skapa serverns privata nyckel en gång. Sista kommandot visar den **publika** nyckeln som Windows behöver.

   ```bash
   sudo apt update && sudo apt install wireguard
   sudo sh -ec 'cd /etc/wireguard; umask 077; if [ ! -e server.key ]; then wg genkey > server.key; fi; wg pubkey < server.key'
   ```

3. Skapa en tom tunnel i WireGuard för Windows. Behåll den genererade raden `PrivateKey` och kopiera datorns **publika** nyckel till servermallen. Fyll i resten av tunneln enligt [Windows-mallen](configs/windows.conf.example). Byt exempeladressen `203.0.113.10` mot instansens publika IPv4-adress och fyll i serverns publika nyckel.
4. Spara den ifyllda [servermallen](configs/server.conf.example) som `/etc/wireguard/wg0.conf` på Ubuntu. Kör `sudo chmod 600 /etc/wireguard/wg0.conf` och `sudo systemctl enable --now wg-quick@wg0`.
5. Slå på vidarebefordran med kommandona nedan. Kontrollera vilket nätverkskort standardrutten använder. I mitt labb var det `ens3`.

   ```bash
   echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/70-wireguard-routing.conf
   sudo sysctl -p /etc/sysctl.d/70-wireguard-routing.conf
   ip -4 route show default
   ```

6. På Ubuntu använde jag följande regler före brandväggens avslutande `REJECT`. Kör dem en gång och byt `ens3` om nätverkskortet heter något annat. Undantaget för `169.254.0.0/16` håller länklokala adresser, däribland molnserverns metadatatjänst, utanför tillåtelsen för vidarebefordran.

   ```bash
   sudo iptables -I INPUT 1 -i ens3 -p udp --dport 51820 -j ACCEPT
   sudo iptables -I FORWARD 1 -i wg0 -o ens3 -s 10.66.66.2/32 ! -d 169.254.0.0/16 -j ACCEPT
   sudo iptables -I FORWARD 1 -i ens3 -o wg0 -d 10.66.66.2/32 -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
   sudo iptables -t nat -A POSTROUTING -s 10.66.66.2/32 -o ens3 -j MASQUERADE
   sudo netfilter-persistent save
   ```

   Kommandot för att spara reglerna fanns på min Oracle-instans. På en Ubuntu-installation som saknar det kan du installera `iptables-persistent`.

## Testa från Windows

Kör följande i en **lokal PowerShell-flik** med tunneln avstängd. Aktivera sedan tunneln och kör samma kommando igen.

```powershell
curl.exe -4 https://api.ipify.org
```

Med tunneln aktiv ska svaret vara instansens publika IPv4-adress. På servern kan `sudo wg show wg0` även visa senaste handskakning och överförda byte.

**Verifierat i labbet:** IP-testet i Windows gav Phoenix-serverns publika IPv4-adress.

**Kvar att verifiera:** DNS- och IPv6-läckor. Windows-mallen inkluderar IPv6-standardrutten `::/0` så att IPv6-trafik styrs mot tunneln. Servern i labbet är konfigurerad för IPv4 och erbjuder ingen IPv6-utgång.

## Om filerna

Mallarna innehåller platshållare. Skapa privata nycklar på respektive enhet och förvara de ifyllda konfigurationerna där.
