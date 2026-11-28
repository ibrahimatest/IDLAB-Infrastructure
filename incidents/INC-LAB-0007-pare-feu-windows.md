# INC-007 — DNS vers DC01 fonctionnel, ping vers DC01 en échec

| Champ | Valeur |
|---|---|
| Date | 15/11/2026 |
| Type | Réel |
| Priorité | P4 — supervision/diagnostic gênés, service DNS non affecté |

## Impact

DC01 ne répond pas au ping depuis le VLAN Users : outil de diagnostic indisponible, et une future supervision par ping le verrait « down » alors qu'il fonctionne.

## Symptômes

- `nslookup dc01.infra.lab` depuis le client : réponse de 10.10.10.2 ✅
- Ping 10.10.10.2 : 100 % de perte.

## Hypothèses

1. Règle OPNsense insuffisante.
2. Pare-feu local de DC01.

## Tests

| # | Test | Résultat | Conclusion |
|---|---|---|---|
| 1 | DNS client → DC01 | ✅ | Chemin réseau et routage OK |
| 2 | Live View OPNsense, filtre 10.10.10.2 | ICMP en **pass** sur OPT1 | OPNsense transmet → hypothèse 1 éliminée |

## Cause

Pare-feu Windows de DC01 : profil **Public** (réseau non identifié), aucune règle autorisant l'ICMP echo entrant. Le DNS passait car l'installation du rôle a créé une règle entrante pour le port 53.

## Résolution

Activation de la règle « Partage de fichiers et d'imprimantes (Demande d'écho – ICMPv4 entrant) » pour le profil actif. Étendue limitée à 10.10.0.0/16 *(à confirmer)*. Pare-feu laissé actif.

## Validation

Ping 10.10.10.2 depuis CLIENT-LNX01 ✅ (TTL 127).

## Leçons

- Le pare-feu Windows filtre l'**entrant** ; le sortant est autorisé par défaut.
- Ne jamais désactiver le pare-feu pour « faire marcher » : ouvrir précisément le flux nécessaire.
- Isoler la cause par élimination : un flux qui passe (DNS) et un qui échoue (ICMP) vers la même cible désignent un filtrage sur la cible.
