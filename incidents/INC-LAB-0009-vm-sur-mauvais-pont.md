# INC-LAB-0009 — Serveurs du VLAN 10 raccordés au pont WAN : passerelle injoignable

| Champ | Valeur |
|---|---|
| Date | 07/12/2026 |
| Type | Réel — erreur de raccordement virtuel (découvert à la création de OLD-APP01) |
| Priorité | P2 — VLAN Serveurs coupé de sa passerelle : plus d'accès aux autres VLAN ni à Internet |
| Début | 22:00 : heure du premier « Destination Host Unreachable » sur OLD-APP01 |
| Fin | 22:40 |

## Impact

- **OLD-APP01** (VM 104) : aucun accès à sa passerelle, donc ni à Internet (`dnf` impossible) ni aux autres VLAN.
- **OLD-DC01** (VM 101) : même coupure. DNS et DHCP injoignables depuis le VLAN 20 via le relais OPNsense ; interface web d'OPNsense injoignable depuis le DC.
- Les deux serveurs **se voyaient entre eux**.

## Symptômes

- Sur OLD-APP01 : `ping 10.10.10.1` → **Destination Host Unreachable**.
- `ip neigh` : `10.10.10.1` en état **FAILED** (aucune réponse ARP).
- Sur OPNsense (console, option 8) : `ping -c3 10.10.10.2` → **100 % de perte**.
- OLD-DC01 ↔ OLD-APP01 : ping OK.

## Hypothèses

1. Mauvaise configuration IP de OLD-APP01 (adresse, masque, passerelle).
2. Pare-feu OPNsense bloquant le VLAN 10.
3. Interface VLAN 10 d'OPNsense absente ou désactivée.
4. Serveurs et OPNsense dans des domaines de diffusion différents (raccordement couche 2).

## Tests

| # | Test | Résultat | Conclusion |
|---|---|---|---|
| 1 | `ip -br a` et `ip r` sur OLD-APP01 | 10.10.10.3/24, passerelle 10.10.10.1 | Hypothèse 1 éliminée |
| 2 | `ip neigh` sur OLD-APP01 | 10.10.10.1 **FAILED** | Échec en **couche 2** (ARP), avant tout filtrage : hypothèse 2 éliminée |
| 3 | Console OPNsense | LAN = `vtnet1_vlan10` → 10.10.10.1/24, active | Hypothèse 3 éliminée |
| 4 | Ping OLD-APP01 ↔ OLD-DC01 | OK | Les deux serveurs partagent un domaine de diffusion… qui n'est pas celui d'OPNsense |
| 5 | Matériel Proxmox d'OPNsense (VM 100) | `net0` → **vmbr0** (WAN, `vtnet0`) ; `net1` → **vmbr1** (`vtnet1`, porteur des VLAN) | Les VLAN internes vivent sur **vmbr1** |
| 6 | Matériel Proxmox de VM 101 et VM 104 | `net0` → **vmbr0**, tag 10 | Hypothèse 4 confirmée |

## Cause

Les interfaces réseau de OLD-DC01 et OLD-APP01 étaient raccordées à **vmbr0**, le pont **WAN** (réseau domestique 192.168.1.0/24), avec le tag VLAN 10. Or OPNsense porte ses sous-interfaces VLAN sur `vtnet1`, raccordée à **vmbr1**.

Le tag 10 était juste, mais sur le **mauvais pont** : les deux serveurs formaient un VLAN 10 isolé sur vmbr0, où ils se voyaient entre eux, sans passerelle. Leurs requêtes ARP pour 10.10.10.1 n'atteignaient jamais OPNsense.

**Cause racine côté OLD-DC01 : à établir.** Le DC fonctionnait le 29/11/2026. Il faut retrouver quand et pourquoi son `net0` est passé sur vmbr0 (*Task History* de la VM 101, ou `/var/log/pve/tasks/` sur l'hôte). *(à compléter)*

## Résolution

- VM 101 et VM 104 : `net0` passé de **vmbr0** à **vmbr1**, tag 10 conservé.

## Validation

- OLD-APP01 : `ping` vers 10.10.10.1, 10.10.10.2 et 1.1.1.1 → OK.
- `ip neigh` : 10.10.10.1 **REACHABLE**, adresse MAC `bc:24:11:94:f5:49` = `net1` d'OPNsense (vérifié dans le matériel Proxmox de la VM 100).
- `sudo dnf check-update` → OK (accès aux dépôts).

## Constat annexe : masque de OPT3 (VLAN 99)

Au cours du diagnostic, la console OPNsense a montré **OPT3 (`vtnet1_vlan99`) en 10.10.99.1/32** au lieu de /24 : aucun hôte du VLAN 99 n'aurait été joignable. Corrigé en **/24** le même soir. Erreur introduite par [CHG-LAB-0003](../changes/CHG-LAB-0003-vlan-supervision-gestion-dc-old.md), dont la validation ne testait aucun hôte dans le VLAN.

## Prévention

- **Convention documentée** dans `architecture/dc-old/` : vmbr0 = WAN uniquement (OPNsense seul) ; toute VM interne → **vmbr1** + tag de son VLAN.
- Contrôle de création de VM : **ping de la passerelle et `ip neigh`** avant toute autre étape.
- Validation d'un nouveau VLAN : un **hôte de test** dans le VLAN, pas seulement l'interface du pare-feu.
- Brique 1 : création des VM par Terraform, pont et tag fixés dans le code.
- Brique 2 : supervision de la joignabilité des passerelles depuis chaque VLAN.

## Leçons

- **Couche par couche :** une entrée ARP en FAILED élimine d'emblée le pare-feu et le routage. Le problème est en dessous.
- Deux machines qui se voient entre elles ne prouvent pas qu'elles sont dans le **bon** réseau.
- Un tag VLAN n'a de sens que sur le bon pont : le même numéro sur deux ponts, ce sont **deux réseaux distincts**.
