# INC-003 — WAN d'OPNsense resté en DHCP malgré une IP fixe

| Champ | Valeur |
|---|---|
| Date | 12–13/11/2026 |
| Type | Réel |
| Priorité | P3 |

## Impact

Le WAN d'OPNsense obtenait 192.168.1.156 (plage DHCP de la box) au lieu de 192.168.1.50 : adresse imprévisible, risque de conflit, plan d'adressage non respecté.

## Symptômes

- Bannière console : `WAN (vtnet0) -> v4: 192.168.1.156/24` + une adresse IPv6 globale.
- Persistant malgré plusieurs saisies de 192.168.1.50.

## Hypothèses

1. Erreur de saisie.
2. Question « Configure IPv4 via DHCP? » validée par défaut (réponse par défaut = oui sur le WAN).
3. Configuration enregistrée mais état en cours non rafraîchi (clients DHCP/DHCPv6 toujours actifs).

## Tests

| # | Test | Résultat |
|---|---|---|
| 1 | Relecture des saisies (captures) | Saisie finale correcte : DHCP = n, .50/24, passerelle .254, DHCPv6 = n |
| 2 | Bannière après saisie correcte | Toujours .156 → hypothèse 3 |

## Cause

Lors des premières tentatives, la question DHCP était validée par défaut (hypothèse 2). Après correction, la **configuration** était bonne mais l'**état en cours** conservait les baux obtenus par les clients DHCP lancés au démarrage.

## Résolution

Redémarrage d'OPNsense : configuration relue, plus de client DHCP sur le WAN.

## Validation

`WAN (vtnet0) -> v4: 192.168.1.50/24`, sans IPv6 ; ping box et Internet ✅.

## Prévention

- Lire chaque question d'assistant ; ne jamais valider un défaut sans le vérifier.
- Toujours contrôler l'**état effectif**, pas seulement la configuration (même logique que `gpresult` pour une GPO).
