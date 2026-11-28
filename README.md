# IDLAB-Infrastructure

Homelab d'administration **systèmes, réseaux et cloud** construit autour d'une entreprise fictive : **IDLAB Corporation**.

> Projet personnel de montée en compétences. Les scénarios reproduisent des situations d'entreprise réalistes ; ce dépôt ne décrit **aucune** infrastructure de production réelle.

## Le scénario

IDLAB Corporation ferme son datacenter historique de Montpellier et migre vers Amsterdam et le cloud. Pendant 24 mois (décembre 2026 → novembre 2028), ce système d'information est construit, supervisé, cassé, diagnostiqué puis migré, brique par brique.

| Site | Rôle | Réseau | Statut |
|---|---|---|---|
| **DC-OLD** · Montpellier | Site historique, à fermer | 10.10.0.0/16 | 🟡 Socle réseau, DNS et DHCP en place |
| **DC-NEW** · Amsterdam | Site cible | 10.20.0.0/16 | ⏳ Mars 2027 |
| **DC-CLOUD** · Azure | Extension hybride | — | ⏳ Juin 2027 |
| Agences et partenaire | Sites distants, flux entrants | — | ⏳ 2027-2028 |

Le fil conducteur : une application métier qui écoute sur **TCP/9671**, conteneurisée, migrée vers Kubernetes, puis ouverte à un partenaire par VPN.

## Méthode

Chaque brique suit la même boucle :

```
Construire → Documenter → Casser → Diagnostiquer → Corriger → Valider → RCA → Automatiser
```

Règle de validation : un job vert, une VM « Running » ou un VPN actif ne clôt rien. Le test de restauration, le test du service et le test métier le font.

## Avancement

| # | Brique | Période | Statut |
|---|---|---|---|
| 0 | Socle réseau de DC-OLD : VLAN, routage inter-VLAN, DNS, DHCP + relais | nov. 2026 | ✅ [Documentation](architecture/dc-old/README.md) |
| 1 | Socle as-code : Git, Docker, Ansible, Terraform | déc. 2026 – janv. 2027 | 🟡 En cours |
| 2 | Observabilité : Prometheus, Grafana, Alertmanager | févr. 2027 | ⏳ |
| 3 | Données : PostgreSQL, restauration chronométrée | févr. 2027 | ⏳ |
| 4 | Conteneurs : k3s, Helm | mars 2027 | ⏳ |
| 5 | Windows et identité : AD, GPO, Entra ID, Intune | avr. 2027 | ⏳ |
| 6 | Cloud hybride : Azure, Terraform | mai – juin 2027 | ⏳ |
| 7 | Sauvegarde : Veeam, règle 3-2-1 | juil. 2027 | ⏳ |
| 8 | Virtualisation : cluster Proxmox, HA | août 2027 | ⏳ |
| 9 | Python et API REST | 2027 | ⏳ |
| 10 | Réseau et pare-feu : VyOS, FortiGate, VPN, SD-WAN | oct. 2027 – avr. 2028 | ⏳ |
| 11 | Cœur opérateur : MPLS, VRF | 2028 | ⏳ |
| 12 | Sécurité et conformité : CIS, ANSSI, audit | 2028 | ⏳ |

## Incidents et changements

| ID | Titre | Statut |
|---|---|---|
| [INC-LAB-0001](incidents/INC-LAB-0001-passerelle-eteinte.md) | Serveur isolé : passerelle injoignable | ✅ |
| [INC-LAB-0002](incidents/INC-LAB-0002-kvm-indisponible.md) | Virtualisation matérielle indisponible (firmware) | ✅ |
| [INC-LAB-0003](incidents/INC-LAB-0003-wan-reste-dhcp.md) | Configuration enregistrée ≠ état réel | ✅ |
| [INC-LAB-0004](incidents/INC-LAB-0004-dns-mauvais-enregistrement.md) | Zone DNS non consultée, mauvais type d'enregistrement | ✅ |
| [INC-LAB-0005](incidents/INC-LAB-0005-interface-down.md) | Interface réseau désactivée | ✅ |
| [INC-LAB-0006](incidents/INC-LAB-0006-deny-implicite-opt1.md) | Deny implicite sur une nouvelle interface pare-feu | ✅ |
| [INC-LAB-0007](incidents/INC-LAB-0007-pare-feu-windows.md) | Pare-feu Windows : ICMP entrant bloqué | ✅ |
| [CHG-LAB-0001](changes/CHG-LAB-0001-reduction-plage-dhcp-box.md) | Réduction de la plage DHCP amont | ✅ |
| [CHG-LAB-0002](changes/CHG-LAB-0002-mise-a-jour-bios.md) | Mise à jour BIOS de l'hyperviseur (correctif SVM) | ✅ |

Bilan : [PM-LAB-0001](postmortems/PM-LAB-0001-dc-old-reseau.md)

## Plateforme

| Machine | Rôle |
|---|---|
| ARCTIC Senza (Ryzen 7 5700G, 32 Go, 1 To NVMe) | Hyperviseur Proxmox VE, virtualisation imbriquée active |
| Mini PC N150 (8 Go) | Hôte Linux léger : Docker, supervision, k3s |
| Dell Precision 3460 | Poste d'administration |
| Switch manageable 802.1Q | Switching physique |

## Organisation du dépôt

```
architecture/   Plan IP, décisions d'architecture, documentation par site
changes/        CHG-LAB-XXXX : changements (objectif, risques, rollback, validation)
incidents/      INC-LAB-XXXX : incidents (symptômes, hypothèses, tests, cause, prévention)
postmortems/    Bilans et leçons apprises
evidence/       Captures et sorties de commandes
templates/      Modèles d'incident et de changement
```

Les dossiers `ansible/`, `terraform/`, `docker-k8s/`, `monitoring/`, `powershell/`, `python/` et `compliance/` apparaissent au fil des briques.
