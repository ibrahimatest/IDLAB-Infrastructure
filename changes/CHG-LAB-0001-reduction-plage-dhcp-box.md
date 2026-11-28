# CHG-001 — Réduction de la plage DHCP de la box

| Champ | Valeur |
|---|---|
| Date | 12/11/2026 |
| Type | Changement standard |
| Statut | ✅ Réalisé |

## Motif

La plage DHCP de la box couvrait 192.168.1.1 → .200. Les IP fixes de Proxmox (.100, sans réservation) et d'OPNsense (.50) étaient **dans** la plage : risque de conflit d'adresse et de perte d'accès à l'interface de gestion.

## Options

1. Déplacer les équipements hors plage (.201+) → impose de changer l'IP de gestion de Proxmox, mémorisée à plusieurs endroits.
2. Réserver les adresses dans la box.
3. **Réduire la plage** pour séparer IP fixes et IP distribuées → retenu.

## Exécution

Plage DHCP de la box : **192.168.1.101 → 192.168.1.200**.

## Validation

- Aucun appareil n'utilisait .50 avant attribution à OPNsense.
- Proxmox toujours joignable sur 192.168.1.100.

## Retour arrière

Restaurer la plage .1 → .200 dans l'interface de la box.
