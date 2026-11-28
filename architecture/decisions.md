# Choix techniques — Lab 01

Format court inspiré des ADR (Architecture Decision Records) : contexte, options, décision, conséquences.

## ADR-01 — Hyperviseur : Proxmox VE

- **Contexte :** Senza dédié au lab, livré sous Windows 11 Famille. L'environnement cible (N3) utilise VMware vSphere/ESXi.
- **Options étudiées :**
  - Hyper-V sur Windows 11 Famille → impossible (Hyper-V absent de l'édition Famille).
  - Windows Server + Hyper-V (type 1) → valable, pratique quotidienne de Windows Server.
  - ESXi 8.0U3e gratuit (type 1) → **éliminé** : carte réseau Realtek RTL8125 (ID PCI `10ec:8125`) absente du Broadcom Compatibility Guide ; ESXi n'embarque plus de pilote Realtek.
  - Proxmox VE (KVM, type 1) → déjà installé, compatible avec la carte.
- **Décision :** Proxmox VE comme hôte des labs 01 à 06 ; ESXi en VM imbriquée pour le lab 07 (carte virtuelle vmxnet3).
- **Conséquences :** une seule couche de virtualisation pour les labs courants ; la pratique vSphere se fera en imbriqué.

## ADR-02 — Segmentation : bridge VLAN-aware isolé

- **Options :** un bridge Linux par segment, ou un bridge unique VLAN-aware avec tag par VM.
- **Décision :** bridge unique **vmbr1**, VLAN-aware, sans port physique, sans IP.
- **Raisons :** comportement identique à un switch 802.1Q (ports d'accès taggés, trunk vers le routeur) ; extensible vers le switch physique au lab 02 ; aucune fuite vers le réseau domestique ; hôte Proxmox non exposé aux VM.

## ADR-03 — Routage inter-VLAN : router-on-a-stick sur OPNsense

- **Décision :** une interface trunk (vtnet1) portant des sous-interfaces VLAN 10 et 20 ; une interface WAN séparée sur vmbr0.
- **Raisons :** équivalent du modèle Cisco (`Gi0/0.10`) et des interfaces VLAN FortiGate ; tout le trafic sortant passe par un point de contrôle unique.
- **Répartition des rôles :** Proxmox transporte les trames étiquetées ; OPNsense ajoute/retire l'étiquette 802.1Q sur ses interfaces VLAN.

## ADR-04 — DHCP : serveur Windows + relais

- **Décision :** DHCP sur DC01 uniquement ; relais DHCP sur OPNsense (interface OPT1) ; aucun serveur DHCP actif sur OPNsense (Dnsmasq sans plage).
- **Raisons :** modèle d'entreprise (serveur DHCP centralisé, relais par VLAN) ; évite un serveur DHCP concurrent (« rogue DHCP »).
- **Mécanisme :** le relais renseigne le champ **giaddr** (10.10.20.1) ; DC01 choisit l'étendue dont le sous-réseau contient cette adresse.

## ADR-05 — DNS : DC01 avec redirecteur

- **Décision :** DC01 fait autorité sur `infra.lab` et sa zone inverse ; redirecteur vers OPNsense (Unbound), qui interroge la box.
- **Raisons :** résolution externe centralisée (contrôlable, mise en cache) ; préparation du lab 03 où DC01 hébergera les enregistrements SRV du domaine.
- **Note :** `idlab.local` réservé au domaine AD du lab 03, pour éviter un conflit de zone lors de la promotion.

## ADR-06 — Filtrage : moindre privilège

- Règle OPT1 large (Users → tout) **temporaire**, à resserrer au lab 06.
- Pare-feu Windows conservé actif sur DC01 ; ouverture ciblée de l'ICMP entrant plutôt que désactivation.
