# INC-006 — DHCP fonctionnel mais aucun trafic depuis le VLAN Users

| Champ | Valeur |
|---|---|
| Date | 15/11/2026 |
| Type | Réel (incident prévu par la conception) |
| Priorité | P2 — segment utilisateurs isolé |

## Impact

Clients du VLAN 20 : bail obtenu, mais aucune communication (passerelle, serveurs, Internet).

## Symptômes

- Bail 10.10.20.100 obtenu via relais.
- Ping 10.10.20.1 et 10.10.10.2 : 100 % de perte.

## Hypothèses

1. Problème de couche 2 (VLAN, tag, trunk).
2. Filtrage sur OPNsense.

## Tests

| # | Test | Résultat | Conclusion |
|---|---|---|---|
| 1 | Bail DHCP obtenu à travers OPNsense | ✅ | Couche 2 fonctionnelle → hypothèse 1 éliminée |
| 2 | Règles Firewall LAN vs OPT1 | LAN : règles « tout autoriser » ; OPT1 : **aucune règle** | Deny implicite |
| 3 | Live View | Première lecture : blocage mDNS (224.0.0.251:5353) sur le WAN → **bruit**, sans rapport | Nécessité de filtrer les journaux |

## Cause

Une interface ajoutée après l'installation (OPT1) démarre sans règle : tout trafic entrant est refusé (*deny implicite*). Le DHCP passait car le relais capte les broadcasts avant le filtrage.

## Résolution

Règle sur OPT1 : Pass, IPv4, source *OPT1 net*, destination any (temporaire, à resserrer au lab 06).

## Validation

Ping passerelle ✅ · Internet ✅ · DNS vers DC01 ✅ · Live View filtré OPT1 en *pass*.

## Leçons

- Firewall **stateful** : les règles s'écrivent dans le sens de l'initiateur ; les réponses sont autorisées par la table d'états, aucune règle de retour sur le LAN.
- Filtrer les journaux par interface ou par source avant de conclure.
- La règle « Block private networks from WAN » bloquera le poste d'administration (192.168.1.x) s'il doit joindre le WAN d'OPNsense.
