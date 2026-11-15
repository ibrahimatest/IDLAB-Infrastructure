# INC-002 — Virtualisation matérielle (KVM) indisponible

| Champ | Valeur |
|---|---|
| Date de détection | 15/11/2026 14:31 |
| Date d'origine réelle | 12/11/2026 (installation) |
| Type | Réel |
| Priorité | P2 — plateforme en mode dégradé |
| Statut | 🟠 Contourné — correction définitive en attente ([CHG-002](../changes/CHG-002-mise-a-jour-bios.md)) |

## Impact

- CLIENT01 (Windows 11) ne démarre pas.
- OPNsense et DC01 fonctionnent en **émulation logicielle (TCG)** depuis leur création : performances fortement dégradées (CPU de DC01 observé à 102 %).

## Symptômes

```
TASK ERROR: KVM virtualisation configured, but not available.
Either disable in VM configuration or enable in BIOS.
```
Après désactivation de KVM sur la VM :
```
kvm: CPU model 'host' requires KVM or HVF
```

## Contexte

Une coupure de courant a eu lieu le jour même ; le Senza a été redémarré manuellement.

## Hypothèses (dans l'ordre où elles ont été considérées)

1. ~~Coupure de courant → BIOS réinitialisé → SVM désactivé~~ — affaiblie : heure BIOS correcte (pile CMOS OK), aucune option SVM dans le BIOS.
2. Problème logiciel (module, noyau) — testé.
3. **Firmware bloquant AMD-V depuis l'origine** — confirmé.

## Tests

| # | Test | Résultat |
|---|---|---|
| 1 | Présence de `/dev/kvm` | ❌ Absent |
| 2 | Flag `svm` **en mot entier** dans `/proc/cpuinfo` | ❌ Absent (sous-fonctions `svm_lock`, `npt`, `vmcb_clean` présentes) |
| 3 | `egrep -c '(vmx\|svm)'` | 16 → **faux positif** (correspond à `svm_lock`) |
| 4 | Journal Proxmox filtré sur `kvm` | `update VM 100: -kvm 0` (12/11), `update VM 101: -kvm 0` (14/11) |
| 5 | Chargement manuel de `kvm_amd` | `Operation not supported` |
| 6 | BIOS : recherche d'une option SVM / Virtualization | Introuvable (Main, Advanced, SMU Common Options, Security) |
| 7 | BIOS : réglages optimisés (F3) | Aucun effet |
| 8 | Noyau mis à jour (7.0.2 → 7.0.14) | Flag toujours absent → piste logicielle écartée |

## Cause

Le Ryzen 7 5700G supporte AMD-V, mais le **firmware du Senza (BIOS 1.06)** ne l'expose pas au système. KVM n'a jamais fonctionné sur cet hôte. La désactivation de KVM, effectuée à la création d'OPNsense et de DC01 pour contourner l'erreur, n'avait pas été documentée et a masqué le problème pendant trois jours.

La coupure de courant était une **corrélation**, pas la cause.

## Contournement

- VM en émulation (KVM désactivé, type de CPU générique).
- Client Windows 11 remplacé par un client Alpine Linux léger pour terminer le lab.

## Résolution définitive

[CHG-002](../changes/CHG-002-mise-a-jour-bios.md) : mise à jour BIOS 1.11. Si échec : ticket au support ARCTIC.

## Dossier d'escalade fournisseur

- Modèle : ARCTIC Senza 5700G (UDPC-1), carte A4FXI_MB_V1.0
- BIOS : 1.06 x64 (08/05/2024)
- CPU : AMD Ryzen 7 5700G
- OS : Proxmox VE, noyau 7.0.14
- Preuves : flag `svm` absent, `modprobe kvm_amd` → *Operation not supported*, aucune option SVM dans le setup, F3 sans effet
- Question : comment activer AMD-V / SVM sur ce modèle ?

## Prévention

- Tout contournement est **documenté** au moment où il est appliqué.
- Les vérifications utilisent des filtres précis (mot entier) pour éviter les faux positifs.
- Un indicateur anormal (CPU constant à 100 %) est investigué, pas attribué par défaut à « Windows qui travaille ».
- BIOS : *Restore on AC power loss* passé sur *Always On* ; onduleur à envisager.

## Leçons

- Une hypothèse se teste ; un fait contradictoire (heure correcte) la fait abandonner.
- Le journal d'audit (qui a changé quoi, quand) a renversé le diagnostic — équivalent de l'historique des Changes ServiceNow.
- « Le service fonctionne » ≠ « le service est sain ».
