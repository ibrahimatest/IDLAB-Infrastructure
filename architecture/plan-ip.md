# Plan d'adressage — Lab 01

## Principes

- Bloc lab : **10.10.0.0/16** (RFC 1918), sans chevauchement avec le réseau domestique (192.168.1.0/24) ni avec les plages Docker par défaut (172.17.0.0/16 et suivantes, dans 172.16.0.0/12).
- **Un VLAN = un sous-réseau.**
- **3ᵉ octet = numéro de VLAN** pour une lecture immédiate.
- Passerelle toujours en **.1** (interface OPNsense).
- IP fixes en début de plage, DHCP séparé, marge entre les deux.
- VLAN 1 non utilisé (VLAN natif par défaut, exposé au VLAN hopping).
- Bloc cohérent avec le futur site « HQ » du lab 06 (10.10.0.0/16 vs Branch 10.20.0.0/16).

## Segments

| Segment | VLAN | Réseau | Passerelle | IP fixes | DHCP | DNS distribué |
|---|---|---|---|---|---|---|
| WAN (domestique) | — | 192.168.1.0/24 | 192.168.1.254 (box) | Proxmox .100, OPNsense .50 | Box : .101 → .200 | — |
| Servers | 10 | 10.10.10.0/24 | 10.10.10.1 | .2 → .30 | Aucun (serveurs en IP fixe) | — |
| Users | 20 | 10.10.20.0/24 | 10.10.20.1 | .2 → .9 | .100 → .200 (DC01 via relais) | 10.10.10.2 |

## Attributions

| Hôte | Adresse | Type |
|---|---|---|
| Box FAI | 192.168.1.254 | Fixe |
| OPNsense WAN | 192.168.1.50 | Fixe |
| Proxmox (gestion) | 192.168.1.100 | Fixe |
| OPNsense LAN (VLAN 10) | 10.10.10.1 | Fixe — passerelle Servers |
| OPNsense OPT1 (VLAN 20) | 10.10.20.1 | Fixe — passerelle Users |
| DC01 | 10.10.10.2 | Fixe |
| CLIENT-LNX01 | 10.10.20.100 | Bail DHCP |

## Réservé pour la suite

| Hôte prévu | Segment |
|---|---|
| DC02, FS01, SQL01, APP01 | VLAN 10, dans .3 → .30 |
| ESXi imbriqué (lab 07) | à définir |
