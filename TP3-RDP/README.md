# TP 3 — Remote Desktop Protocol (RDP)

## Objectif
Configurer RDP pour accéder à un ordinateur à distance depuis un client Windows et un client Linux, puis activer le serveur RDP intégré à VirtualBox.

## Environnement
- **Serveur RDP Windows** : PC « FallouBook », Windows 11 Professionnel 26H2 (build 26300), IP 172.20.10.7
- **VM** : « FallouBook », VirtualBox 7.2.22, Ubuntu 20.04.6 LTS, réseau en pont, IP 172.20.10.12
- **Clients** : Connexion Bureau à distance (mstsc) ; Remmina 1.4 + plugin RDP (dans la VM)
- **Réseau** : partage de connexion Wi-Fi, 172.20.10.0/28
- Le port 3389 étant pris par Windows, le serveur RDP de VirtualBox utilise le port **3390**.

---
# Partie 1 — Activer le Bureau à distance sur Windows

### 1. Version de Windows
La version Home ne peut pas être serveur RDP. Ici : Windows 11 Professionnel.
```powershell
Get-CimInstance Win32_OperatingSystem | Format-List Caption, Version, BuildNumber, CSName, OSArchitecture
```
![Figure 48](images/fig48.png)
*Figure 48 — Spécifications de Windows*

![Figure 49](images/fig49.png)
*Figure 49 — Édition et build en PowerShell*

### 2. Activation
Paramètres > Système > Bureau à distance.
```powershell
Get-ItemProperty 'HKLM:\System\CurrentControlSet\Control\Terminal Server' | Select-Object fDenyTSConnections
Get-Service TermService
Get-NetTCPConnection -LocalPort 3389 -State Listen
```
![Figure 50](images/fig50.png)
*Figure 50 — Bureau à distance activé*

![Figure 51](images/fig51.png)
*Figure 51 — Registre, service TermService et port 3389*

### 3. Accès des utilisateurs
Les membres du groupe Administrateurs peuvent se connecter. NLA activée.
```powershell
whoami
net localgroup Administrateurs
net localgroup 'Utilisateurs du Bureau à distance'
```
![Figure 52](images/fig52.png)
*Figure 52 — Propriétés système, onglet Utilisation à distance*

![Figure 53](images/fig53.png)
*Figure 53 — Le compte Fallou est administrateur*

### 4. Pare-feu
```powershell
Get-NetFirewallRule -Group '@FirewallAPI.dll,-28752' | Format-Table DisplayName, Enabled, Direction, Profile, Action
```
![Figure 54](images/fig54.png)
*Figure 54 — Règles de pare-feu Bureau à distance activées*

![Figure 55](images/fig55.png)
*Figure 55 — Pare-feu Windows Defender : Bureau à distance autorisé*

### 5. Adresse IP
```powershell
ipconfig
hostname
```
![Figure 56](images/fig56.png)
*Figure 56 — Adresse IP du serveur Windows : 172.20.10.7*

---
# Partie 2 — Client Windows (mstsc)

```powershell
mstsc /v:172.20.10.7:3390
```
Le client et le serveur Windows étant le même PC, la connexion a été faite vers la VM via le serveur RDP de VirtualBox (Partie 4).

![Figure 57](images/fig57.png)
*Figure 57 — Onglet Général*

![Figure 58](images/fig58.png)
*Figure 58 — Onglet Affichage*

![Figure 59](images/fig59.png)
*Figure 59 — Onglet Ressources locales*

![Figure 60](images/fig60.png)
*Figure 60 — Onglet Expérience*

![Figure 61](images/fig61.png)
*Figure 61 — Session RDP ouverte sur la VM Ubuntu*

---
# Partie 3 — Client Linux (Remmina)

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```
Connexion RDP vers 172.20.10.7. Remmina affiche le certificat du serveur, demande les identifiants, puis Windows indique qu'un utilisateur est déjà connecté (une seule session interactive sur Windows 11 Pro).

![Figure 62](images/fig62.png)
*Figure 62 — Remmina : nouvelle connexion RDP vers 172.20.10.7*

---
# Partie 4 — Serveur RDP de VirtualBox (VRDE)

Fourni par l'Extension Pack Oracle (7.2.22), port 3390, authentification « Null » comme dans l'énoncé, flux chiffré en TLS.
```bash
VBoxManage controlvm FallouBook vrdeport 3390
VBoxManage controlvm FallouBook vrde on
VBoxManage showvminfo FallouBook
```
![Figure 63](images/fig63.png)
*Figure 63 — VRDE activé : port 3390, authentification null*

![Figure 64](images/fig64.png)
*Figure 64 — Gestionnaire VirtualBox : port 3390*

## Conclusion
Serveur RDP configuré sous Windows 11 Pro, connexion depuis Linux (Remmina), puis activation du VRDE pour piloter une VM depuis Windows (mstsc).
Sécurité : garder NLA activée, limiter les utilisateurs, ne pas exposer le port 3389 sur Internet (VPN), ne jamais laisser l'authentification « Null » hors TP, désactiver Bureau à distance et VRDE en fin de TP.
