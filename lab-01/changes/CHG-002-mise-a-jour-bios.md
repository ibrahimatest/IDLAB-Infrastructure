# CHG-002 — Mise à jour du BIOS du Senza (1.06 → 1.11)

| Champ | Valeur |
|---|---|
| Date prévue | À planifier |
| Type | Changement normal — **risque élevé** (firmware) |
| Statut | 📋 Planifié |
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

## Si échec

Ticket support ARCTIC avec le dossier de preuves de INC-002.
