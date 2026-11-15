# INC-001 — DC01 sans réseau : passerelle injoignable

| Champ | Valeur |
|---|---|
| Date | 14/11/2026 |
| Type | Réel |
| Priorité | P2 — serveur isolé du réseau |
| Durée | ~30 min |

## Impact

DC01 sans aucune connectivité : ni passerelle, ni Internet, ni DNS.

## Symptômes

- Windows : « Réseau non identifié — Pas d'Internet ».
- Ping 10.10.10.1 : « Impossible de joindre l'hôte de destination », réponse émise par **10.10.10.2** lui-même.

## Hypothèses

1. Erreur de configuration IP dans Windows.
2. Problème de couche 2 : VLAN, tag, bridge, interface OPNsense.
3. Filtrage sur OPNsense.

## Tests

| # | Test | Résultat | Conclusion |
|---|---|---|---|
| 1 | `ipconfig /all` | IP, masque, passerelle, DNS conformes | Hypothèse 1 éliminée |
| 2 | Ping passerelle | Échec, message émis localement | Échec ARP probable |
| 3 | Table ARP (`arp -a`) | **Aucune entrée** pour 10.10.10.1 | Couche 2 : les machines ne se voient pas |
| 4 | État de la VM OPNsense dans Proxmox | **Arrêtée** | Cause trouvée |

## Cause

VM OPNsense arrêtée (non redémarrée après un arrêt de l'hôte) et sans démarrage automatique.

## Résolution

Démarrage d'OPNsense.

## Validation

Ping passerelle ✅ (TTL 64), box ✅ (TTL 63), 8.8.8.8 ✅, résolution `microsoft.com` ✅.

## Prévention

- Démarrage automatique activé sur OPNsense (ordre 1, délai) et DC01 (ordre 2).
- Réflexe : vérifier d'abord que l'équipement est **allumé et joignable** avant d'analyser la configuration.

## Leçons

- « Délai d'attente dépassé » = paquet émis sans réponse. « Impossible de joindre l'hôte » venant de sa propre IP = échec ARP, couche 2.
- Un hôte démarre dans l'ordre de ses dépendances : passerelle avant serveurs.
