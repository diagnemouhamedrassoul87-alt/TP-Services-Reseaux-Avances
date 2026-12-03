# TP 1 — SSH

## 1. Objectif
Comprendre SSH (port TCP 22) : confidentialité, authentification et intégrité. Installer OpenSSH, se connecter, utiliser les clés Ed25519, transférer des fichiers avec `scp` et faire passer HTTP et MariaDB dans des tunnels SSH.

## 2. Environnement

| Élément | Serveur SSH | Client SSH |
|---|---|---|
| Machine | VM GNOME Boxes (KVM/QEMU) | Machine hôte physique |
| Système | Ubuntu 25.10 | Fedora 44 |
| Nom d'hôte | hackiller | ZEUS |
| Utilisateur | momo-kane | fallou |
| Adresse IP | 10.0.2.15/24 (NAT) | 192.168.1.90 (Wi-Fi) |
| Logiciels | openssh-server 10.0p1, Apache2, MariaDB 11.8 | OpenSSH client, client MariaDB, navigateur |
| Accès SSH | port 22 | 127.0.0.1:2222 → 10.0.2.15:22 |

### Redirection de port (NAT QEMU)
```bash
virsh -c qemu:///session qemu-monitor-command ubuntu25.10- --hmp \
  'hostfwd_add hostnet0 tcp:127.0.0.1:2222-:22'
```
Connexion : `ssh -p 2222 momo-kane@127.0.0.1`

## 3. Installation et vérification du serveur
```bash
sudo apt update
sudo apt install -y openssh-server apache2 mariadb-server net-tools
sudo systemctl enable --now ssh
```
![Figure 1](images/fig01.png)
*Figure 1 — Vérification de l'installation d'openssh-server*

![Figure 2](images/fig02.png)
*Figure 2 — Statut du service ssh*

![Figure 3](images/fig03.png)
*Figure 3 — Port 22 en écoute (IPv4 et IPv6)*

![Figure 4](images/fig04.png)
*Figure 4 — Adresse IP du serveur (enp1s0)*

## 4. Connexion SSH depuis le client
Première connexion : vérification de l'empreinte ED25519, enregistrement dans `~/.ssh/known_hosts`. Si la clé change ensuite, SSH bloque la connexion (protection contre l'homme du milieu).

![Figure 5](images/fig05.png)
*Figure 5 — Première connexion et vérification de l'empreinte*

![Figure 6](images/fig06.png)
*Figure 6 — Commandes exécutées sur le serveur, puis déconnexion*

## 5. Clés SSH
### 5.1 Génération sur le serveur
```bash
ssh-keygen -t ed25519
```
![Figure 7](images/fig07.png)
*Figure 7 — Génération de la paire ED25519 sur le serveur*

![Figure 8](images/fig08.png)
*Figure 8 — Contenu de ~/.ssh et clé publique*

### 5.2 Authentification par clé depuis le client
> Pour qu'un client se connecte sans mot de passe, c'est **sa** clé publique qui doit être dans `authorized_keys` du serveur.

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_tp_ssh -C "client-fedora-tp"
ssh-copy-id -i ~/.ssh/id_tp_ssh.pub -p 2222 momo-kane@127.0.0.1
ssh -i ~/.ssh/id_tp_ssh -p 2222 momo-kane@127.0.0.1
```
![Figure 9](images/fig09.png)
*Figure 9 — Génération de la paire de clés du client*

![Figure 10](images/fig10.png)
*Figure 10 — ssh-copy-id*

![Figure 11](images/fig11.png)
*Figure 11 — Connexion sans mot de passe et authorized_keys*

### 5.3 Transfert avec scp
```bash
scp -i ~/.ssh/id_tp_ssh -P 2222 momo-kane@127.0.0.1:~/.ssh/id_ed25519.pub ~/tp_ssh/cle_publique_serveur.pub
scp -i ~/.ssh/id_tp_ssh -P 2222 ~/tp_ssh/fichier_client.txt momo-kane@127.0.0.1:/home/momo-kane/
```
![Figure 12](images/fig12.png)
*Figure 12 — Transferts scp dans les deux sens*

## 6. Tunnels SSH
Syntaxe : `ssh -L port_local:hôte_destination:port_destination utilisateur@serveur_ssh`

### 6.1 Apache (port 80)
```bash
ssh -i ~/.ssh/id_tp_ssh -p 2222 -f -N -L 1024:127.0.0.1:80 momo-kane@127.0.0.1
ss -tlnp | grep 1024
curl http://localhost:1024
```
![Figure 13](images/fig13.png)
*Figure 13 — Accès direct impossible, tunnel créé, page récupérée via le port 1024*

![Figure 14](images/fig14.png)
*Figure 14 — Page web affichée dans le navigateur via le tunnel*

### 6.2 MariaDB (port 3306)
```bash
sudo dnf install -y mariadb
ssh -i ~/.ssh/id_tp_ssh -p 2222 -f -N -L 3307:127.0.0.1:3306 momo-kane@127.0.0.1
mariadb -h 127.0.0.1 -P 3307 -u tpuser -p tp_ssh
```
![Figure 15](images/fig15.png)
*Figure 15 — Installation du client MariaDB sur Fedora*

![Figure 16](images/fig16.png)
*Figure 16 — Accès à MariaDB via le tunnel (port 3307)*

## 7. Difficultés rencontrées

- **Démarrage sur l'ISO** : la VM redémarrait sur l'image d'installation. Solution : éjecter l'ISO (`virsh change-media … --eject`).
- **VM injoignable depuis l'hôte** : NAT GNOME Boxes. Solution : redirection de port 127.0.0.1:2222 → 10.0.2.15:22.
- **Connection refused avec ssh-copy-id** : commande lancée dans la VM au lieu du client. Solution : l'exécuter sur le client.
- **Sens de la copie de clé** : la clé du client doit être déposée sur le serveur (voir 5.2).

## 8. Conclusion
SSH sécurise l'accès distant au-delà du simple terminal : clés plus sûres que les mots de passe, tunnels pour protéger HTTP/MySQL en n'exposant qu'un seul port.
Durcissement en production : `PasswordAuthentication no`, `PermitRootLogin no`, changer le port, installer fail2ban.
