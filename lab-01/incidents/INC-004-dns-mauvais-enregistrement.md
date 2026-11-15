# INC-004 — Zone DNS interne non consultée et enregistrement de mauvais type

| Champ | Valeur |
|---|---|
| Date | 15/11/2026 |
| Type | Réel (erreurs de configuration) |
| Priorité | P3 |

## Impact

Les tests de la zone `infra.lab` donnaient des résultats trompeurs : réponses correctes en apparence, mais venant d'un autre serveur que DC01.

## Symptômes

- `nslookup` : serveur par défaut = **OPNsense.internal (10.10.10.1)**.
- Résolution inverse de 10.10.10.1 → `OPNsense.internal` au lieu de `opnsense.infra.lab`.
- Zone `infra.lab` : SOA, NS `dc01.`, **NS `opnsense.`** ; aucun enregistrement A. Zone inverse vide.

## Hypothèses

1. DC01 n'utilise pas encore son propre DNS.
2. Enregistrements absents ou mal typés.

## Tests

| # | Test | Résultat |
|---|---|---|
| 1 | Serveur affiché par `nslookup` | 10.10.10.1 → c'est Unbound (OPNsense) qui répond |
| 2 | Contenu de la zone | NS créé à la place d'un A ; aucun A, donc aucun PTR |

## Cause

1. Étape « DC01 utilise son propre DNS » non encore appliquée.
2. `opnsense` créé comme **Serveur de noms (NS)** au lieu d'**Hôte (A)**.

## Résolution

- Suppression du NS `opnsense` ; création des A `dc01` et `opnsense` avec PTR associés.
- DNS de DC01 passé à 10.10.10.2.

## Validation

Serveur par défaut dc01.infra.lab ✅ · `microsoft.com` ✅ · `dc01.infra.lab` → 10.10.10.2 ✅ · inverse 10.10.10.1 → opnsense.infra.lab ✅

## Prévention / leçons

- Toujours vérifier **quel serveur répond** avant de juger un enregistrement.
- A = nom → IP ; PTR = IP → nom ; NS = serveur faisant autorité sur la zone.
- Un NS erroné devient critique avec plusieurs DNS (lab 03) : les transferts de zone sont autorisés par défaut aux serveurs listés en NS.
- Résoudre son propre nom d'hôte ne teste pas le DNS (réponse locale, section *Question*) ; tester un nom externe (section *Answer*).
