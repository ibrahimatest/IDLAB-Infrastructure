# CHG-002 — Mise à jour du BIOS du Senza (1.06 → 1.11)

| Champ | Valeur |
|---|---|
| Date de réalisation | 25/11/2026 |
| Type | Changement normal — **risque élevé** (firmware) |
| Statut | ✅ Réalisé |
| Lié à | [INC-002](../incidents/INC-002-kvm-indisponible.md) |

## Motif

AMD-V (SVM) n'est pas exposée au système : `/dev/kvm` absent, flag `svm` absent, chargement de `kvm_amd` refusé. Aucune option SVM dans le BIOS. BIOS installé en retard de deux versions.

## Inventaire

| Élément | Valeur |
|---|---|
| Modèle | ARCTIC Senza 5700G — System Model UDPC-1 |
| Carte mère | A4FXI_MB_V1.0 |
| BIOS actuel | 1.06 x64, build 08/05/2024 |
| BIOS cible | 1.11 (14/07/2025), variante **UEFI Shell** (Windows absent de la machine) |
| Source | Site support ARCTIC |

## Plan

1. Lire la notice du paquet constructeur et la suivre à la lettre.
2. Arrêt propre : DC01, puis OPNsense, puis l'hôte.
3. Clé USB préparée selon la notice.
4. Flash sur alimentation stable, sans interruption.
5. Après flash : réglages par défaut chargés → remettre *Restore on AC power loss* sur *Always On* ; rechercher une option SVM.

## Validation

- `/dev/kvm` présent.
- Flag `svm` trouvé **en mot entier** dans `/proc/cpuinfo`.
- KVM réactivé sur OPNsense, DC01, CLIENT01 ; VM démarrées dans l'ordre.

## Retour arrière

Limité (pas de downgrade garanti). Risque principal : coupure pendant le flash. Mitigation : créneau calme, idéalement onduleur.

**Cause racine confirmée :** dans les BIOS antérieurs à la 1.10, SVM était désactivé par défaut, sans option pour le réactiver dans le setup. Les notes de version ARCTIC de la 1.10 indiquent : « Set SVM default enabled ». La 1.11, cumulative, conserve ce correctif.

## Mesure avant / après

| Indicateur | BIOS 1.06 | BIOS 1.11 |
|---|---|---|
| Flag `svm` (mot entier, nombre de threads) | 0 | 16 |
| `/dev/kvm` | Absent | Présent |
| Module `kvm_amd` | Refusé | Chargé |
| CPU de DC01 au repos | 60 à 100 % (émulation) | ~1 à 2 % (KVM) |

Graphique : [`evidence/20261125_INC002_cpu-avant-apres.png`](../evidence/20261125_INC002_cpu-avant-apres.png)

Après correction : KVM réactivé sur toutes les VM, type de CPU `host` sur OPNsense et DC01, test de non-régression réseau validé.

## Résultat

**Version appliquée :** 1.11 (14/07/2025), variante UEFI Shell, via clé USB FAT32, fichiers à la racine.

**Contrôles avant flash :**
- Notes de version lues : la 1.10 corrige SVM (« Set SVM default enabled »).
- Le fichier `A4FXI111.rom` correspond à la carte mère `A4FXI_MB_V1.0`.
- VM arrêtées dans l'ordre inverse des dépendances : client → DC01 → OPNsense → hôte.

**Vérification en 3 niveaux :**

| Niveau | Contrôle | Résultat |
|---|---|---|
| 1. BIOS | Version (onglet Main) | ✅ 1.11 |
| 2. Système | Version lue depuis Proxmox (DMI) | ✅ 1.11 |
| 3. Fonctionnel | `svm` = 16, `/dev/kvm` présent, `kvm_amd` chargé | ✅ |

**Réglage restauré après flash :** *Restore on AC power loss* → **Always On**.

**Escalade ARCTIC :** non nécessaire.
