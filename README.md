# Homelab Infrastructure Systèmes & Réseaux

Portfolio de labs orientés **administration infrastructure N3** : réseau, Windows Server, Active Directory, virtualisation, firewall, supervision.

## Méthode

Chaque lab suit le même cycle, inspiré de l'exploitation en production :

```
Construire → Documenter → Casser (incident simulé) → Diagnostiquer → Corriger → Valider → RCA → Automatiser
```

Chaque incident, réel ou simulé, est documenté avec : impact, symptômes, hypothèses, tests, cause, résolution, validation, prévention.

## Plateforme

| Machine | Rôle |
|---|---|
| ARCTIC Senza (Ryzen 7 5700G, 32 Go, 1 To NVMe) | Hyperviseur Proxmox VE |
| Dell Precision 3460 | Poste d'administration |
| Mini PC N150 (8 Go) | Monitoring / cible de sauvegarde (labs 9-10) |
| Switch manageable 802.1Q | Switching physique (lab 2) |

## Avancement

| Lab | Sujet | Statut |
|---|---|---|
| [01](lab-01/README.md) | TCP/IP, VLAN, routage inter-VLAN, DNS, DHCP + relais | ✅ Construction terminée — incidents simulés à venir |
| 02 | Switching : VLAN, trunk, STP, LACP | ⏳ |
| 03 | Active Directory | ⏳ |
| 04 | Windows Server, GPO, TLS | ⏳ |
| 05 | SMB / NTFS, AGDLP | ⏳ |
| 06 | Firewall / VPN IPsec | ⏳ |
| 07 | Virtualisation et reprise | ⏳ |
| 08 | RAID | ⏳ |
| 09 | Supervision | ⏳ |
| 10 | Sauvegarde / PRA | ⏳ |

## Structure d'un lab

```
lab-XX/
├── README.md        Synthèse : objectif, architecture, résultat
├── architecture/    Topologie, plan d'adressage, choix techniques
├── build/           Étapes de construction et validations
├── changes/         Changements (format Change ITSM)
├── incidents/       Un fichier par incident
├── evidence/        Captures d'écran et sorties de commandes
├── scripts/         Automatisation (Ansible, PowerShell)
└── postmortem/      Bilan et leçons apprises
```
