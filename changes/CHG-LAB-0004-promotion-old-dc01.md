# CHG-LAB-0004 — Promotion de OLD-DC01, premier contrôleur du domaine OLD.LOCAL

| Champ | Valeur |
|---|---|
| Date de réalisation | 29/11/2026 |
| Type | Changement normal |
| Risque | Élevé (création de l'annuaire, impact sur DNS, DHCP et temps) |
| Statut | ✅ Réalisé, avec incident induit ([INC-LAB-0008](../incidents/INC-LAB-0008-dhcp-non-autorise.md)) |
| Site | DC-OLD |

## Objectif

Créer la forêt **old.local** et faire de OLD-DC01 (10.10.10.2) son premier contrôleur de domaine, serveur DNS et catalogue global.

## Périmètre

| Élément | Concerné | Détail |
|---|---|---|
| OLD-DC01 | ✅ | Renommage, rôle AD DS, promotion |
| DNS | ✅ | Nouvelles zones intégrées à AD ; migration depuis `infra.lab` |
| DHCP | ✅ | Autorisation dans AD, option 015 |
| Temps (NTP) | ✅ | OLD-DC01 devient la référence horaire du domaine |
| Clients | ⚠️ | Suffixe DNS distribué modifié (`infra.lab` → `old.local`) |

## Précontrôles

- [x] Nom d'ordinateur Windows : **OLD-DC01** (renommé **avant** la promotion ; nom de la VM Proxmox aligné)
- [x] IP fixe 10.10.10.2, DNS pointant sur lui-même
- [x] Fuseau horaire Paris (Kerberos tolère 5 minutes d'écart au maximum)
- [x] Snapshot « pré-promotion »
- [ ] Licence : « Non activé », édition d'évaluation non confirmée — **risque accepté**
- [ ] Mises à jour Windows : jamais installées — **risque accepté**

## Mise en œuvre

| # | Action | Choix |
|---|---|---|
| 1 | Installation du rôle AD DS | Avec les outils d'administration |
| 2 | Promotion : nouvelle forêt | Domaine racine `old.local` |
| 3 | Niveaux fonctionnels forêt et domaine | Windows Server 2016 (le plus élevé proposé par Server 2022) |
| 4 | Options du contrôleur | Serveur DNS, catalogue global |
| 5 | Mot de passe DSRM | Défini, stocké dans le gestionnaire de mots de passe |
| 6 | Nom NetBIOS | `OLD` |
| 7 | Chemins (base, journaux, SYSVOL) | Par défaut |
| 8 | Vérification de la configuration requise | 2 avertissements attendus : algorithmes NT 4.0 refusés (sécurité par défaut), délégation DNS impossible (pas de zone parente `local`) |

## Validation — dcdiag

| Test | Résultat | Analyse |
|---|---|---|
| Connectivity, Advertising, FrsEvent, SysVolCheck | ✅ | |
| VerifyReferences, tests de partitions, LocatorCheck, Intersite | ✅ | |
| **DFSREvent** | ❌ Faux échec | Erreur DFSR 1202 à 19:26, **avant** la promotion (AD absent). Puis 4602 à 20:02 : SYSVOL initialisé avec succès ; 6018 à 20:07. Le test lit les 24 dernières heures |
| **SystemLog** | ❌ | DHCP non autorisé (1046, 1059) → [INC-LAB-0008](../incidents/INC-LAB-0008-dhcp-non-autorise.md) ; source de temps absente ; SPN WinRM non créés ; avertissements informatifs (IPv6 lien-local, certificats Secure Boot 1801, DCOM 10016) |
| KccEvent | ⚠️ | Index NLS reconstruits (normal sur un DC neuf) ; recommandations de durcissement : signature LDAP et liaison de canal → brique 12 |

## Services dépendants

| Service | Avant | Après |
|---|---|---|
| DHCP | Non autorisé après promotion : aucun bail distribué | Autorisé ; option 015 = `old.local` |
| Temps | Source : *Local CMOS Clock* | Source : **10.10.10.1** (OPNsense), couche 3 |
| DNS — zone directe | `infra.lab` (fichier) | `old.local` intégrée à AD ; A `opnsense` créé, `old-dc01` inscrit dynamiquement |
| DNS — zone inversée | Fichier, sans mise à jour dynamique ; PTR vers `infra.lab` | **Intégrée à AD**, mises à jour **sécurisées uniquement** ; PTR inscrits |
| DNS — `infra.lab` | En service | **Supprimée** ; `nslookup dc01.infra.lab` → Non-existent domain |

Tests de bout en bout :
- `nslookup 10.10.10.1` → `opnsense.old.local` ✅
- `nslookup 10.10.10.2` → `OLD-DC01.old.local` ✅ (après `ipconfig /registerdns`)
- Client du VLAN 20 : bail 10.10.20.100, `search old.local`, résolution de `old-dc01.old.local` ✅

## Retour arrière

Avant toute réplication : restauration du snapshot « pré-promotion ».

⚠️ Dès qu'un second contrôleur existera, **ne plus jamais restaurer le snapshot d'un DC** : risque de *USN rollback* (corruption de la réplication). Passer alors par la sauvegarde d'état système et la restauration en mode DSRM.

## Post-contrôles

- [ ] Relancer `dcdiag` après 24 h : DFSREvent attendu au vert
- [ ] Vérifier les SPN WinRM de OLD-DC01 avant le mois 2 (Ansible via WinRM)
- [ ] Vérifier l'édition et la licence de Windows ; installer les mises à jour
- [ ] Vérifier que la règle ICMP entrante s'applique au profil **Domaine**
- [ ] Vérifier la baisse de la dispersion NTP
- [ ] DNS client du DC : actuellement `::1` (défini par la promotion) ; à revoir avec DC02 (préféré = autre DC, secondaire = bouclage)

## Leçon

Le changement a cassé un **service voisin**, le DHCP, ce que le plan n'avait pas anticipé. Désormais, tout plan de changement contient une section « services dépendants » avec un test de bout en bout pour chacun.
