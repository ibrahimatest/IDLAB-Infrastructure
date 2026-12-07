# Plan IP global — IDLAB

Plan d'adressage de référence d'IDLAB Corporation pour l'ensemble des sites, sur toute la durée du projet (décembre 2026 → novembre 2028).

## Principes

- Adressage privé **RFC 1918**, sans chevauchement entre sites : condition des VPN site à site.
- **Un VLAN = un sous-réseau.**
- **Même numéro de VLAN = même rôle** sur tous les sites.
- Sous-réseau = `10.<site>.<VLAN>.0/24`, **passerelle en `.1`**.
- IP fixes en début de plage, DHCP séparé, marge entre les deux.
- VLAN 1 jamais utilisé (VLAN natif par défaut, exposé au VLAN hopping).
- Blocs d'agences **contigus et alignés** pour permettre le **résumé de routes**.
- On ne choisit pas l'adresse d'un partenaire : en cas de conflit, on fait du NAT de notre côté.

## Répartition globale de 10.0.0.0/8

| Bloc | Usage | Remarque |
|---|---|---|
| 10.10.0.0/16 | DC-OLD · Montpellier | Site historique, à fermer |
| 10.20.0.0/16 | DC-NEW · Amsterdam | Site cible |
| 10.30.0.0/16 | DC-CLOUD · Azure | Hub-and-spoke |
| 10.42.0.0/16 | ⚠️ **Réservé k3s** (pods) | Plage par défaut de k3s, à ne jamais utiliser ailleurs |
| 10.43.0.0/16 | ⚠️ **Réservé k3s** (services) | Idem |
| 10.60.0.0/14 | Agences (10.60 → 10.63) | Résumé unique annoncé au siège |
| 10.255.0.0/16 | Infrastructure | Loopbacks, liens point à point, tunnels |

Hors 10.0.0.0/8 :

| Bloc | Usage | Remarque |
|---|---|---|
| 172.16.10.0/24 | Partenaire | Imposé par le partenaire ; poste 172.16.10.20 → TCP/9671 par VPN |
| 192.168.1.0/24 | Réseau domestique (WAN du lab) | Intouchable |
| 172.17.0.0/16 et suivants | Réseaux Docker par défaut | Sans conflit avec les blocs ci-dessus |

## Catalogue de VLAN

| VLAN | Rôle | DC-OLD / DC-NEW | Agences |
|---|---|---|---|
| 10 | Serveurs | ✅ | ✅ |
| 20 | Postes | ✅ | ✅ |
| 30 | Invités (Wi-Fi) | — | ✅ |
| 40 | Supervision | ✅ | ✅ |
| 50 | Voix | Réservé (projet 07) | Réservé |
| 99 | Gestion (administration des équipements) | ✅ | ✅ |

## DC-OLD · 10.10.0.0/16

| VLAN | Nom | Sous-réseau | Passerelle | IP fixes | DHCP | Statut |
|---|---|---|---|---|---|---|
| 10 | Serveurs | 10.10.10.0/24 | 10.10.10.1 | .2 → .30 | Aucun | ✅ En service |
| 20 | Postes | 10.10.20.0/24 | 10.10.20.1 | .2 → .9 | .100 → .200 (via relais) | ✅ En service |
| 40 | Supervision | 10.10.40.0/24 | 10.10.40.1 | .2 → .30 | Aucun | ⏳ À créer |
| 99 | Gestion | 10.10.99.0/24 | 10.10.99.1 | .2 → .50 | Aucun | ⏳ À créer |

Attributions :

| Hôte | Adresse | Remarque |
|---|---|---|
| OPNsense (WAN) | 192.168.1.50 | Passerelle amont 192.168.1.254 |
| OPNsense (VLAN 10 / 20) | 10.10.10.1 / 10.10.20.1 | Passerelles |
| DC01 → **OLD-DC01** | 10.10.10.2 | DNS, DHCP ; futur contrôleur de OLD.LOCAL (renommage avant promotion) |
| OLD-APP01 | 10.10.10.3 / 10.10.10.10 |
| OLD-FS01 | 10.10.10.11 / 10.10.10.20 |
| OLD-LNX01 | 10.10.10.21 / 10.10.10.30 |

## DC-NEW · 10.20.0.0/16

| VLAN | Nom | Sous-réseau | Passerelle | IP fixes | DHCP | Statut |
|---|---|---|---|---|---|---|
| 10 | Serveurs | 10.20.10.0/24 | 10.20.10.1 | .2 → .30 | Aucun | ⏳ Mars 2027 |
| 20 | Postes | 10.20.20.0/24 | 10.20.20.1 | .2 → .9 | .100 → .200 | ⏳ |
| 40 | Supervision | 10.20.40.0/24 | 10.20.40.1 | .2 → .30 | Aucun | ⏳ |
| 99 | Gestion | 10.20.99.0/24 | 10.20.99.1 | .2 → .50 | Aucun | ⏳ |

## DC-CLOUD · Azure · 10.30.0.0/16

Azure réserve **5 adresses** par sous-réseau : les 4 premières et la dernière.

| VNet | Sous-réseau | Plage | Remarque |
|---|---|---|---|
| Hub · 10.30.0.0/22 | `GatewaySubnet` | 10.30.0.0/27 | Nom imposé : passerelle VPN |
| | `AzureFirewallSubnet` | 10.30.1.0/26 | Nom imposé, /26 minimum |
| | `AzureBastionSubnet` | 10.30.2.0/26 | Nom imposé, /26 minimum |
| Spoke · 10.30.10.0/24 | Serveurs | 10.30.10.0/24 | Charges de travail |

## Agences · 10.60.0.0/14

| Bloc | Site | Statut |
|---|---|---|
| 10.60.0.0/16 | Réserve | — |
| 10.61.0.0/16 | Agence01 | ⏳ 2027 |
| 10.62.0.0/16 | Agence02 | ⏳ 2027 |
| 10.63.0.0/16 | Réserve | — |

Chaque agence active les VLAN 10, 20, 30, 40 et 99 selon le schéma `10.<agence>.<VLAN>.0/24`. Exemple : postes d'Agence01 = 10.61.20.0/24, passerelle 10.61.20.1.

Route résumée annoncée au siège : **10.60.0.0/14**.

## Infrastructure · 10.255.0.0/16

| Plage | Usage | Découpage |
|---|---|---|
| 10.255.0.0/24 | Loopbacks des routeurs | Un /32 par routeur (router-ID OSPF, source BGP et MPLS) |
| 10.255.1.0/24 | Liens point à point (WAN, cœur MPLS) | Un /31 par lien (RFC 3021) |
| 10.255.2.0/24 | Interfaces de tunnel VPN | Un /31 ou /30 par tunnel |
