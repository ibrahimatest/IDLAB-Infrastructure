# Topologie — Lab 01

## Vue physique

```
[Box FAI 192.168.1.254]
        │
   [Switch]──────────[Dell Precision 3460]  poste d'administration
        │
[ARCTIC Senza — Proxmox VE 192.168.1.100]
   nic0 (Realtek RTL8125 2.5 GbE) ── vmbr0
```

## Vue logique (dans Proxmox)

```
vmbr0 (relié à nic0 → réseau domestique)
   └── OPNsense net0 (vtnet0) ── WAN 192.168.1.50/24

vmbr1 (VLAN-aware, aucun port physique, aucune IP)
   ├── OPNsense net1 (vtnet1)     trunk, sans tag Proxmox
   │      ├── vtnet1_vlan10 → LAN  10.10.10.1/24
   │      └── vtnet1_vlan20 → OPT1 10.10.20.1/24
   ├── DC01 net0                  accès, tag 10
   ├── CLIENT-LNX01 net0          accès, tag 20
   └── CLIENT01 net0              accès, tag 20 (réservé lab 03)
```

## Machines virtuelles

| VMID | Nom | OS | vCPU / RAM | Réseau | Rôle |
|---|---|---|---|---|---|
| 100 | OPNsense | OPNsense 26.7 | 2 / 2 Go | vmbr0 + vmbr1 (trunk) | Firewall, routage inter-VLAN, NAT, relais DHCP, DNS (Unbound) |
| 101 | DC01 | Windows Server 2022 | 2 / 4 Go | vmbr1 tag 10 | DNS, DHCP |
| 102 | CLIENT01 | Windows 11 Entreprise (éval.) | 2 / 4 Go | vmbr1 tag 20 | Client du domaine — en attente de KVM (lab 03) |
| 103 | CLIENT-LNX01 | Alpine Linux 3.24 (live) | 1 / 512 Mo | vmbr1 tag 20 | Client de test léger |

## Identification des interfaces OPNsense

| Interface Proxmox | MAC | Interface OPNsense | Rôle |
|---|---|---|---|
| net0 | BC:24:11:1D:F9:F7 | vtnet0 | WAN |
| net1 | BC:24:11:94:F5:49 | vtnet1 | Trunk VLAN 10/20 |

Les interfaces ont été identifiées par adresse MAC, et non par leur ordre d'apparition.

## Chaînes de dépendances

```
Démarrage : OPNsense (ordre 1, délai 30-60 s) → DC01 (ordre 2) → clients
Arrêt     : ordre inverse
DNS       : client → DC01 → redirecteur OPNsense (Unbound) → box → Internet
DHCP      : client (broadcast VLAN 20) → relais OPNsense (OPT1) → DC01 (unicast, giaddr 10.10.20.1)
```
