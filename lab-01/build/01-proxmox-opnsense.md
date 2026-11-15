# Build 01 — Réseau Proxmox et OPNsense

Date : 12/11/2026

## 1. Préparation

- Réduction de la plage DHCP de la box à .101 → .200 pour sortir Proxmox (.100) et OPNsense (.50) de la plage distribuée → [CHG-001](../changes/CHG-001-reduction-plage-dhcp-box.md).
- Création de **vmbr1** : Linux Bridge, aucun port physique, aucune IP, option VLAN aware cochée. Appliqué avec *Apply Configuration*, sans redémarrage. vmbr0 inchangé.

## 2. VM OPNsense (VMID 100)

| Paramètre | Valeur | Justification |
|---|---|---|
| OS type | Other | FreeBSD |
| vCPU / RAM / disque | 2 / 2 Go / 20 Go SCSI (iothread) | Contrôleur VirtIO SCSI, plus performant que l'IDE |
| net0 | vmbr0, sans tag, VirtIO, firewall Proxmox désactivé | WAN non étiqueté vers la box ; un seul firewall dans la chaîne |
| net1 | vmbr1, sans tag, VirtIO, firewall désactivé | Trunk : OPNsense gère les étiquettes |

Points d'attention rencontrés :
- Premier jet avec `tag=1` sur le WAN : la box aurait reçu des trames étiquetées et les aurait ignorées. Corrigé avant création.
- Disque d'installation choisi par **taille et type** (`da0`, 20 Go) et non par position (`cd0` = ISO).
- ISO éjectée avant le redémarrage post-installation.

## 3. Configuration console

1. Création des VLAN 10 et 20 sur **vtnet1** (identifiée par sa MAC).
2. Affectation : WAN = vtnet0, LAN = vtnet1_vlan10, OPT1 = vtnet1_vlan20.
   - L'auto-détection (`a`) est inopérante pour une interface VLAN : saisie du nom exact.
3. Adressage :
   - WAN : 192.168.1.50/24 statique, passerelle 192.168.1.254, DNS = passerelle, pas d'IPv6.
   - LAN : 10.10.10.1/24, sans passerelle, sans DHCP.
   - OPT1 : 10.10.20.1/24, sans passerelle, sans DHCP.
   - Interface web conservée en HTTPS.

⚠️ À l'installation, OPNsense avait affecté par défaut LAN = vtnet0 avec 192.168.1.1/24 et DHCP actif — donc exposé au réseau domestique. Corrigé immédiatement par la réaffectation.

## 4. Validation

| Test | Résultat |
|---|---|
| Bannière console : WAN .50, LAN 10.10.10.1, OPT1 10.10.20.1 | ✅ (après [INC-003](../incidents/INC-003-wan-reste-dhcp.md)) |
| Ping box depuis OPNsense | ✅ |
| Ping IP Internet depuis OPNsense | ✅ |

## 5. Post-build

- Snapshot de référence.
- Démarrage automatique activé, ordre 1, délai de démarrage avant la VM suivante.
