# Postmortem — Lab 01 (phase construction)

Période : 10/11/2026 → 15/11/2026

## Résumé

Réseau segmenté en deux VLAN derrière un firewall OPNsense, avec DNS et DHCP centralisés sur un serveur Windows et relais DHCP pour le VLAN utilisateurs. Objectif de construction atteint. Sept incidents réels diagnostiqués et documentés, dont un problème de plateforme (KVM) non résolu à ce jour.

## Chronologie

| Date | Événement |
|---|---|
| 10/11 | Choix de la plateforme : Hyper-V écarté (Windows Famille), ESXi écarté (carte Realtek non supportée) → Proxmox |
| 11/11 | Plan d'adressage 10.10.0.0/16, VLAN 10/20, conventions |
| 12/11 | CHG-001, création vmbr1, installation OPNsense ; INC-003 |
| 14/11 | DC01 installé ; INC-001 |
| 15/11 | DNS (INC-004), DHCP + relais, détection INC-002, client Alpine (INC-005), INC-006, INC-007 → validation finale |

## Ce qui a bien fonctionné

- Conception avant construction : le plan d'adressage n'a pas été modifié une fois validé.
- Méthode de diagnostic couche par couche, du plus proche au plus lointain.
- Collecte de preuves avant correction (table ARP, Live View, journal d'audit, `modprobe`).
- Snapshots de référence à chaque étape validée.

## Ce qui a moins bien fonctionné

- Contournement KVM appliqué sans être documenté → masqué trois jours, diagnostic initialement orienté vers une fausse cause.
- Valeurs par défaut d'assistants acceptées sans lecture (INC-003).
- Vérification par filtre trop large (`egrep vmx|svm` → faux positif).

## Leçons clés

1. Un VLAN = un sous-réseau ; deux VLAN = deux domaines de broadcast.
2. Configuration ≠ état réel : toujours vérifier l'état effectif.
3. Vérifier qui répond (DNS, DHCP) avant de juger la réponse.
4. Firewall stateful : règles dans le sens de l'initiateur ; deny implicite sur les nouvelles interfaces.
5. Corrélation ≠ causalité (coupure de courant vs KVM).
6. Tout contournement est un changement : il se documente.

## Actions

| # | Action | Échéance | Statut |
|---|---|---|---|
| 1 | CHG-002 : mise à jour BIOS 1.11 | 25/11/2026 | ✅ |
| 2 | Si échec : ticket support ARCTIC | — | ➖ Non nécessaire |
| 3 | Réactiver KVM sur les VM et démarrer CLIENT01 | 25/11/2026 | ✅ KVM réactivé · CLIENT01 reporté (poste de OLD.LOCAL, IDLAB) |
| 4 | Vérifier le renouvellement du bail (28800 s) | 25/11/2026 | ✅ |
| 5 | Confirmer l'étendue de la règle ICMP de DC01 | Prochaine session | 📋 |
| 6 | Phase incidents simulés : mauvais DNS, mauvaise passerelle, DHCP épuisé, port bloqué, APIPA | IDLAB mois 1 | ➡️ Reportée dans IDLAB |
| 7 | Resserrer la règle OPT1 | Lab 06 | 📋 |
| 8 | Étudier un onduleur pour le Senza | — | 💡 |
