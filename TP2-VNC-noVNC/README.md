# TP 2 — VNC, tunnel SSH et noVNC

## Objectif
Installer un serveur VNC sur Linux, s'y connecter, sécuriser avec un tunnel SSH, puis rendre le bureau accessible depuis un navigateur grâce à noVNC.

## Environnement
- **Serveur** : VM « FallouBook » (VirtualBox 7.2.22), Ubuntu 20.04.6 LTS, réseau en pont, IP 192.168.1.15 (192.168.1.9 après redémarrage, DHCP)
- **Logiciels** : TigerVNC 1.10.1, XFCE 4.14, noVNC (GitHub), websockify 0.13.0
- **Client** : Windows 11 Pro (192.168.1.4), TigerVNC Viewer 1.16.2, OpenSSH, Microsoft Edge
- **Compte** : `vboxuser` (sudo). Session VNC XFCE sur l'affichage `:1` → port 5901

---
# Partie 1 — Serveur VNC

### 1. Mise à jour
```bash
sudo apt update && sudo apt upgrade -y
```
![Figure 17](images/fig17.png)
*Figure 17 — Système à jour*

### 2. Installation de TigerVNC
```bash
sudo apt install tigervnc-standalone-server -y
```
![Figure 18](images/fig18.png)
*Figure 18 — Installation de tigervnc-standalone-server*

### 3. Installation de XFCE
```bash
sudo apt install xfce4 xfce4-goodies -y
```
![Figure 19](images/fig19.png)
*Figure 19 — Installation de xfce4 et xfce4-goodies*

### 4. Initialisation
```bash
vncpasswd
vncserver :1
```
Affichage `:1` → port 5900 + 1 = 5901.

![Figure 20](images/fig20.png)
*Figure 20 — Premier lancement : affichage :1 (port 5901)*

### 5. Arrêt du serveur
```bash
vncserver -kill :1
```
![Figure 21](images/fig21.png)
*Figure 21 — Arrêt du serveur VNC :1*

### 6. Fichier `~/.vnc/xstartup`
```bash
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
```
```bash
chmod +x ~/.vnc/xstartup
```
![Figure 22](images/fig22.png)
*Figure 22 — xstartup ouvert dans nano*

![Figure 23](images/fig23.png)
*Figure 23 — xstartup rendu exécutable*

### 7. Relance
```bash
vncserver :1 -localhost no -geometry 1280x800
vncserver -list
ss -tlnp | grep 5901
```
![Figure 24](images/fig24.png)
*Figure 24 — Session :1 en écoute sur 0.0.0.0:5901*

---
# Partie 2 — Connexion depuis un client

TigerVNC Viewer 1.16.2 (exécutable autonome, signature vérifiée). Adresse : `192.168.1.15:1`.

![Figure 25](images/fig25.png)
*Figure 25 — TigerVNC Viewer : connexion à 192.168.1.15:1*

![Figure 26](images/fig26.png)
*Figure 26 — Authentification VNC : connexion non sécurisée*

![Figure 27](images/fig27.png)
*Figure 27 — Bureau XFCE distant, terminal avec ip a*

![Figure 28](images/fig28.png)
*Figure 28 — Gestionnaire de fichiers dans la session distante*

---
# Partie 3 — Sécurisation par tunnel SSH

```bash
vncserver -kill :1
vncserver :1 -localhost yes -geometry 1280x800
ss -tlnp | grep 5901
```
![Figure 29](images/fig29.png)
*Figure 29 — Serveur VNC en écoute sur 127.0.0.1:5901 seulement*

```bash
ssh -L 5901:localhost:5901 vboxuser@192.168.1.15
```
![Figure 30](images/fig30.png)
*Figure 30 — Tunnel SSH ouvert depuis Windows*

![Figure 31](images/fig31.png)
*Figure 31 — Client VNC dirigé vers localhost:5901*

![Figure 32](images/fig32.png)
*Figure 32 — Authentification via le tunnel*

### Vérification du chiffrement
```bash
ss -tn state established '( sport = :5901 )'
who
```
```powershell
Get-NetTCPConnection -State Established | Where-Object { $_.RemotePort -in 5901,22 }
```
![Figure 33](images/fig33.png)
*Figure 33 — Côté serveur : connexion 5901 locale et session SSH*

![Figure 34](images/fig34.png)
*Figure 34 — Côté client : vncviewer → ::1:5901, ssh → 192.168.1.15:22*

Le message « This connection is not secure » reste affiché : le client ignore le tunnel. Le trafic VNC est bien encapsulé dans SSH.

---
# noVNC — Bureau distant dans un navigateur

### Étape 1 : installation
```bash
sudo apt install git -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
sudo apt install python3-pip -y
sudo pip3 install websockify
```
![Figure 35](images/fig35.png)
*Figure 35 — Clonage de noVNC dans /opt/noVNC*

![Figure 36](images/fig36.png)
*Figure 36 — Contenu de /opt/noVNC*

![Figure 37](images/fig37.png)
*Figure 37 — Installation de websockify 0.13.0*

### Étape 2 : configuration VNC
Identique à la Partie 1 (figures 20 à 24). VNC écoute sur `localhost:5901`.

### Étape 3 : lancement
```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5901
```
![Figure 38](images/fig38.png)
*Figure 38 — novnc_proxy : port 6080 → localhost:5901*

![Figure 39](images/fig39.png)
*Figure 39 — Page d'accueil noVNC*

![Figure 40](images/fig40.png)
*Figure 40 — noVNC demande le mot de passe*

![Figure 41](images/fig41.png)
*Figure 41 — Bureau XFCE dans le navigateur*

### Étape 5 : tunnel SSH
```bash
ssh -L 6080:localhost:6080 vboxuser@192.168.1.15
```
Accès : `http://localhost:6080/vnc.html`

![Figure 42](images/fig42.png)
*Figure 42 — Tunnel SSH pour le port 6080*

![Figure 43](images/fig43.png)
*Figure 43 — noVNC via le tunnel*

![Figure 44](images/fig44.png)
*Figure 44 — Connexions au port 6080 depuis 127.0.0.1*

### Étape 6 : démarrage automatique (systemd)
Deux services : `vncserver@1.service` (VNC en écoute locale) et `novnc.service` (websockify sur 6080).
```bash
sudo systemctl daemon-reload
sudo systemctl enable vncserver@1.service novnc.service
```
Lien symbolique ajouté car TigerVNC nomme son PID avec le nom complet de la machine : `~/.vnc/FallouBook:1.pid`.

![Figure 45](images/fig45.png)
*Figure 45 — Services systemd activés*

![Figure 46](images/fig46.png)
*Figure 46 — Après redémarrage : services actifs, ports 5901 et 6080*

![Figure 47](images/fig47.png)
*Figure 47 — Connexion noVNC réussie après redémarrage*

## Questions de réflexion

**Utilité de Websockify ?** Un navigateur ne sait parler que HTTP/WebSocket. Websockify traduit les connexions WebSocket en TCP vers le serveur VNC, sert les fichiers noVNC et peut gérer le TLS (wss://).

**noVNC vs clients standards ?** Un client natif parle RFB en TCP directement sur le port 590x. noVNC est un client JavaScript : rien à installer, mais il faut websockify et un port web (6080). Il passe mieux les pare-feu (HTTP/WebSocket, port 443 possible).

**Avantages / inconvénients de noVNC**
- Avantages : aucun logiciel à installer, multiplateforme, intégrable dans un portail web, HTTPS possible.
- Inconvénients : performances un peu inférieures, dépendance au navigateur (raccourcis, presse-papiers), service de plus à sécuriser, HTTP non chiffré par défaut (TLS ou tunnel SSH nécessaire).

## Conclusion et bonnes pratiques
- Ne jamais exposer VNC (590x) en clair : `-localhost yes` + tunnel SSH.
- Mot de passe VNC limité à 8 caractères : combiner avec SSH (clés).
- noVNC : HTTPS ou tunnel SSH ; idéalement websockify sur 127.0.0.1.
- Pare-feu (ufw) et désactivation des services inutilisés : `sudo systemctl disable --now vncserver@1 novnc`.
