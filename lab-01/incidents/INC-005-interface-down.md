# INC-005 — Client Linux : « Network is down »

| Champ | Valeur |
|---|---|
| Date | 15/11/2026 |
| Type | Réel |
| Priorité | P4 |

## Impact

CLIENT-LNX01 sans adresse IP.

## Symptômes

- `udhcpc` : `sendto: Network is down` en boucle.
- Plus tard : ping de sa propre IP en échec.

## Hypothèses

1. Aucun serveur DHCP ne répond (VLAN, relais).
2. Interface réseau désactivée.

## Tests

| # | Test | Résultat |
|---|---|---|
| 1 | Lecture exacte du message | Le discover n'est **pas émis** → ce n'est pas un problème de serveur DHCP |
| 2 | `ip addr` | `eth0: <BROADCAST,MULTICAST> ... state DOWN` — drapeau **UP** absent ; `lo` également DOWN |

## Cause

Alpine en mode live n'active pas automatiquement les interfaces : `eth0` et `lo` désactivées administrativement (équivalent Cisco : *administratively down*).

## Résolution

Activation de `eth0` puis de `lo` ; relance de `udhcpc`.

## Validation

`eth0` : UP, LOWER_UP, 10.10.20.100/24 · ping de sa propre IP ✅ (via `lo`).

## Leçons

- Lire l'erreur **exacte** : « Network is down » (interface) ≠ « discover sans offre » (DHCP) ≠ « offre d'un serveur inattendu » (rogue DHCP).
- Ne pas regrouper deux symptômes sous une même cause : le ping local dépendait de `lo`, pas du firewall.
- Les concepts sont universels, les outils changent : client DHCP BusyBox `udhcpc` au lieu de `dhclient`.
