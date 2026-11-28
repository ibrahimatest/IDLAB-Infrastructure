# Build 03 — Relais DHCP et client du VLAN Users

Date : 15/11/2026

## 1. Relais DHCP sur OPNsense

- Vérification préalable : Dnsmasq actif mais **aucune plage DHCP** → pas de serveur concurrent.
- Relais DHCPv4 : destination 10.10.10.2, écoute sur **OPT1** (côté clients). Service démarré.

## 2. Client

CLIENT01 (Windows 11 Entreprise éval., TPM 2.0, UEFI) créé mais non démarrable sans KVM ([INC-002](../incidents/INC-002-kvm-indisponible.md)). Remplacé pour ce lab par un client léger :

| Paramètre | Valeur |
|---|---|
| VM | CLIENT-LNX01 (VMID 103) |
| OS | Alpine Linux 3.24.4 standard, en mode live (aucun disque) |
| CPU / RAM | 1 vCPU générique / 512 Mo, KVM désactivé |
| Réseau | vmbr1, **tag 20**, VirtIO |

## 3. Obtention du bail

- Interfaces `lo` et `eth0` activées ([INC-005](../incidents/INC-005-interface-down.md)).
- Client DHCP BusyBox `udhcpc` sur eth0 : discover → offre 10.10.20.100 du serveur 10.10.10.2 → bail obtenu.
- Bail visible dans la console DHCP de DC01.

Bail renouvelé le 25/11/2026 : **28800 s (8 h)**, conforme à l'étendue. L'ancienne valeur (720000 s) correspondait au bail obtenu avant la correction de la durée.

> CLIENT-LNX01 est un client **éphémère** (Alpine en mode live, sans disque) : interfaces et bail sont à reconfigurer à chaque démarrage (`lo` et `eth0` à activer, puis `udhcpc`).

## 4. Filtrage

- Règle OPT1 : Pass, IPv4, source *OPT1 net*, destination any — « Lab01 – Users vers tout (temporaire) » ([INC-006](../incidents/INC-006-deny-implicite-opt1.md)).
- Aucune règle de retour nécessaire : OPNsense est **stateful**.

## 5. Validation finale

| Test | Résultat |
|---|---|
| Ping propre IP | ✅ |
| Ping 10.10.20.1 | ✅ TTL 64 |
| Résolution `dc01.infra.lab` | ✅ 10.10.10.2 |
| Ping 10.10.10.2 | ✅ TTL 127 (128 − 1 saut) |
| Ping 8.8.8.8 | ✅ |
| Live View OPNsense filtré OPT1 | ✅ trafic en *pass* |


