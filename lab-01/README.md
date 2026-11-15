# Lab 01 — TCP/IP, VLAN, routage inter-VLAN, DNS, DHCP

**Statut :** construction terminée le 15/11/2026 · phase incidents simulés à venir

## Objectif

Construire un réseau d'entreprise miniature segmenté en VLAN, avec un firewall/routeur central, un serveur DNS/DHCP Windows et un client dans un VLAN séparé qui obtient sa configuration via un relais DHCP.

## Architecture en bref

```
                 Box FAI 192.168.1.254
                        │  (réseau domestique 192.168.1.0/24)
                 vmbr0 ─┤
                        │ WAN 192.168.1.50
                  ┌─────┴──────┐
                  │  OPNsense  │  router-on-a-stick
                  └─────┬──────┘
                        │ trunk 802.1Q (vtnet1)
                 vmbr1 (bridge VLAN-aware, isolé, sans IP)
              ┌─────────┴─────────┐
        VLAN 10 Servers      VLAN 20 Users
        10.10.10.0/24        10.10.20.0/24
              │                   │
          DC01 .2            CLIENT-LNX01
        DNS + DHCP          (DHCP via relais)
```

Détails : [topologie](architecture/topologie.md) · [plan d'adressage](architecture/plan-adressage.md) · [choix techniques](architecture/choix-techniques.md)

## Ce qui a été mis en place

| Brique | Détail |
|---|---|
| Hyperviseur | Proxmox VE, bridge interne VLAN-aware isolé du réseau domestique |
| Firewall / routeur | OPNsense 26.7, WAN + 2 interfaces VLAN sur un trunk |
| DNS | DC01 (Windows Server 2022) : zone `infra.lab`, zone inverse 10.10.10.0/24, redirecteur vers OPNsense |
| DHCP | DC01 : étendue Users 10.10.20.100–200, bail 8 h, options 003/006/015 |
| Relais DHCP | OPNsense, interface OPT1 (VLAN 20) → 10.10.10.2 |
| Filtrage | Règle explicite sur OPT1 ; règle ICMP entrante ciblée sur DC01 |

## Validation finale

| Test depuis le client (VLAN 20) | Résultat |
|---|---|
| Bail DHCP obtenu via relais | ✅ 10.10.20.100, serveur 10.10.10.2 |
| Ping passerelle 10.10.20.1 | ✅ |
| Ping DC01 10.10.10.2 (inter-VLAN) | ✅ TTL 127 |
| Résolution `dc01.infra.lab` | ✅ |
| Ping Internet 8.8.8.8 | ✅ |

## Incidents rencontrés pendant la construction

| ID | Incident | Couche | Cause |
|---|---|---|---|
| [INC-001](incidents/INC-001-passerelle-eteinte.md) | DC01 « Réseau non identifié » | 2 | VM OPNsense arrêtée |
| [INC-002](incidents/INC-002-kvm-indisponible.md) | VM refusant de démarrer (KVM) | Matériel/firmware | AMD-V bloquée par le firmware |
| [INC-003](incidents/INC-003-wan-reste-dhcp.md) | WAN OPNsense resté en DHCP | 3 | État en cours ≠ configuration |
| [INC-004](incidents/INC-004-dns-mauvais-enregistrement.md) | Zone DNS non consultée / mauvais type d'enregistrement | 7 | Enregistrement NS au lieu de A ; client DNS pointant ailleurs |
| [INC-005](incidents/INC-005-interface-down.md) | `udhcpc` : « Network is down » | 1-2 | Interfaces eth0 et lo désactivées |
| [INC-006](incidents/INC-006-deny-implicite-opt1.md) | DHCP OK mais aucun ping | 3-4 | Aucune règle sur OPT1 (deny implicite) |
| [INC-007](incidents/INC-007-pare-feu-windows.md) | DNS OK mais ping DC01 KO | 3 | Pare-feu Windows, ICMP entrant bloqué |

## Limitation connue

La virtualisation matérielle (AMD-V) n'est pas exposée par le firmware du Senza (BIOS 1.06). Les VM tournent en émulation logicielle (TCG). Voir [INC-002](incidents/INC-002-kvm-indisponible.md) et [CHG-002](changes/CHG-002-mise-a-jour-bios.md).

## Bilan

[Postmortem du lab](postmortem/lab-01-postmortem.md)
