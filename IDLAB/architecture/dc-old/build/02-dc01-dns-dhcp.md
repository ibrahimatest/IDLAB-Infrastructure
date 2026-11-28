# Build 02 — DC01 : système, DNS, DHCP

Dates : 14/11/2026 – 15/11/2026

## 1. VM DC01 (VMID 101)

| Paramètre | Valeur |
|---|---|
| OS type | Microsoft Windows 11/2022/2025 (active les optimisations Windows de Proxmox) |
| Machine / firmware | q35 / OVMF (UEFI) + disque EFI |
| CPU / RAM | 2 vCPU (type générique) / 4 Go |
| Disque | 60 Go SCSI, discard + iothread |
| Réseau | vmbr1, **tag 10** (port d'accès), VirtIO, firewall Proxmox désactivé |
| Lecteurs | ISO Windows Server 2022 + ISO virtio-win |
| Agent QEMU | Activé |

Installation : édition Desktop Experience, installation personnalisée, pilote **vioscsi (2k22/amd64)** chargé pour voir le disque, puis outils invités virtio-win (pilote réseau + agent).


## 2. Configuration de base

- Nom : DC01 · fuseau Paris (préparation Kerberos, tolérance 5 min)
- IP 10.10.10.2/24, passerelle 10.10.10.1, DNS initial 10.10.10.1

Avant configuration, l'agent remontait **169.254.181.87** (APIPA) : comportement attendu, aucun DHCP sur le VLAN Servers par conception.

Validation réseau : passerelle ✅ (après [INC-001](../incidents/INC-001-passerelle-eteinte.md)), box ✅ (TTL 63), Internet ✅, résolution `microsoft.com` ✅.

## 3. Rôle DNS

- Redirecteur : 10.10.10.1 (Unbound sur OPNsense).
- Zone principale directe **infra.lab** : A `dc01` → 10.10.10.2, A `opnsense` → 10.10.10.1.
- Zone inverse **10.10.10.in-addr.arpa** : PTR créés avec les enregistrements A.
- DNS de DC01 basculé sur **10.10.10.2** (il s'interroge lui-même).

| Test | Résultat |
|---|---|
| Serveur par défaut de `nslookup` | ✅ dc01.infra.lab (10.10.10.2) |
| `microsoft.com` | ✅ (redirecteur) |
| `dc01.infra.lab` | ✅ 10.10.10.2 |
| Inverse 10.10.10.1 | ✅ opnsense.infra.lab |

Voir [INC-004](../incidents/INC-004-dns-mauvais-enregistrement.md).

## 4. Rôle DHCP

| Paramètre | Valeur |
|---|---|
| Étendue | Users-VLAN20, 10.10.20.100 → 10.10.20.200 /24 |
| Exclusions | Aucune (IP fixes .2 → .9 hors plage) |
| Bail | 8 heures |
| 003 Routeur | 10.10.20.1 |
| 006 DNS | 10.10.10.2 |
| 015 Domaine | infra.lab |
| État | Active |

Autorisation AD : non applicable (DC01 hors domaine à ce stade, à faire au lab 03).

## 5. Pare-feu Windows

Règle « Partage de fichiers et d'imprimantes (Demande d'écho – ICMPv4 entrant) » activée pour le profil actif. Étendue recommandée : 10.10.0.0/16. Voir [INC-007](../incidents/INC-007-pare-feu-windows.md).

## 6. Post-build

Snapshots « dc01-base », « dc01-dns-ok », « lab01-build-ok ». Démarrage automatique, ordre 2.
