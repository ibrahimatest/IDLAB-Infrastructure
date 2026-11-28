# Preuves — Lab 01

Dépose ici les captures d'écran et sorties de commandes qui prouvent chaque étape et chaque incident.

## Convention de nommage

`AAAAMMJJ_<ID>_<sujet>.png` — exemples :

| Fichier | Contenu |
|---|---|
| `20261112_BUILD01_vmbr1.png` | Page Network Proxmox avec vmbr1 |
| `20261113_BUILD01_opnsense-console.png` | Bannière WAN .50 / LAN / OPT1 |
| `20261114_INC001_arp-vide.png` | Ping « impossible de joindre » + table ARP |
| `20261115_INC002_journal-kvm.jpg` | Journal Proxmox `-kvm 0` + `modprobe` refusé |
| `20261115_INC002_bios-main.jpg` | Page Main du BIOS (version 1.06) |
| `20261115_INC004_zone-ns.png` | Zone infra.lab avec le NS erroné |
| `20261115_BUILD03_udhcpc-bail.png` | Échange DHCP et bail 10.10.20.100 |
| `20261115_INC006_regles-opt1.png` | Règles OPT1 vides / règle ajoutée |
| `20261115_BUILD03_validation-finale.png` | Pings et nslookup depuis CLIENT-LNX01 |

## Avant de publier (repo public)

Vérifie qu'aucune capture ne contient :
- mot de passe, clé, token ;
- empreinte du certificat ou identifiants de session ;
- information de ton employeur (noms internes, tickets, adresses réelles) ;
- ton adresse IPv6 publique (visible sur une capture de la console OPNsense — floute-la).
