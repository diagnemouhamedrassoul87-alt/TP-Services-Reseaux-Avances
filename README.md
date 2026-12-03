# TP Services Réseaux Avancés — Accès et prise de contrôle à distance

**DGI-ESP / UCAD — L3 GLSI — Année universitaire 2026-2027**
**Enseignant :** Dr. GUEYE
**Réalisé par :** Serigne Fallou Ndiaye et Mohamed Rassoul Diagne
**Dates :** 25 et 26 novembre 2026

## Contenu du dépôt

| TP | Sujet | Dossier |
|----|-------|---------|
| TP 1 | SSH : installation, clés, scp, tunnels | [TP1-SSH](./TP1-SSH) |
| TP 2 | VNC (TigerVNC), tunnel SSH et noVNC | [TP2-VNC-noVNC](./TP2-VNC-noVNC) |
| TP 3 | RDP : Windows, Remmina, VRDE VirtualBox | [TP3-RDP](./TP3-RDP) |

📄 Rapport complet en PDF : [rapport/Rapport-TP-SSH-VNC-noVNC-RDP.pdf](./rapport/Rapport-TP-SSH-VNC-noVNC-RDP.pdf)

## Structure

```
.
├── README.md
├── rapport/
│   └── Rapport-TP-SSH-VNC-noVNC-RDP.pdf
├── TP1-SSH/
│   ├── README.md
│   └── images/
├── TP2-VNC-noVNC/
│   ├── README.md
│   └── images/
└── TP3-RDP/
    ├── README.md
    └── images/
```

## Comparaison VNC / RDP

| Critère | VNC / noVNC | RDP |
|---|---|---|
| Serveur | TigerVNC + XFCE sur Ubuntu 20.04 (VM) | Windows 11 Pro ; VRDE de VirtualBox pour la VM |
| Ports | TCP 5900 + n° d'affichage (5901) ; 6080 pour noVNC | TCP/UDP 3389 (3390 pour la VM) |
| Principe | Transmet l'image de l'écran (protocole RFB) | Ouvre une session distante, transmet affichage et ressources locales |
| Chiffrement | Aucun par défaut : tunnel SSH (ou TLS pour noVNC) | TLS et NLA intégrés |
| Clients testés | TigerVNC Viewer, navigateur (noVNC) | mstsc, Remmina |

## Conclusion générale

Le TP SSH met en place un accès distant sécurisé (clés, scp, tunnels). Ces tunnels chiffrent ensuite VNC et noVNC. Le TP RDP met en œuvre le Bureau à distance sur Windows 11 Pro et sur une VM via VirtualBox.
Principes communs : ne pas exposer le service directement, chiffrer le trafic (SSH pour VNC, TLS/NLA pour RDP), authentification forte (clés SSH, NLA), limiter les comptes autorisés, désactiver les services inutilisés.
