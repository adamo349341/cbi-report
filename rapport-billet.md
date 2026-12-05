---
title: Le billet fantôme | Rapport d'enquête
author:
date: 05/12/2026
lang: fr
titlepage: true
---

# Synthèse

Le 2026-11-28, le billet BIL-503517 a servi à deux admissions distinctes (porte Sud puis porte Est) avant qu'une troisième tentative sur ce même billet ne soit refusée pour « déjà utilisé ». Il est établi que deux reçus différents ont été émis pour ce billet et qu'un export produit par un compte temporaire (tmp-2c7b) contenait ce même billet ; le chemin exact entre cet export et la copie présentée aux portes reste suggéré, non prouvé. L'action prioritaire est de corriger la passerelle pour qu'elle applique une admission unique par billet, la cause racine confirmée étant l'absence de cette règle d'unicité (collision de reçu ayant permis la double admission de BIL-840835).

# Périmètre et démarche

Les vérifications ont porté exclusivement sur les pièces fournies dans mon dossier personnel (journal des portes, audit des comptes, pièces GRC) et sur ma billetterie de test propre, accessible à l'adresse qui m'a été attribuée, avec mon compte invité (`invite-e066c`). Je n'ai interrogé aucun autre port, service ou dossier que les miens, conformément à la lettre de mission : l'espace candidat n'est pas une cible.

Outils utilisés : `unzip`, `gunzip`, `cat` / `grep`, recherche par Ctrl+F dans un éditeur de texte sur `journal-portes.csv`, `journal-portes.jsonl` et `audit-comptes.csv` ; `yara-python` 4.5.4 pour la rédaction et le test de la règle YARA ; Suricata pour la rédaction et le test de la règle réseau ; navigateur pour les vérifications sur la billetterie de test.

Démarche : extraction des archives, puis recherche ciblée de chaque identifiant d'enregistrement (AUD-, E-) dans les journaux correspondants pour en extraire l'horodatage et le contexte, avant de recouper les résultats entre le journal des portes et l'audit des comptes.

# Tronc commun

## Chronologie

Du plus ancien au plus récent, chaque enregistrement avec son repère :

1. **AUD-21FEE1B7FE** — 15:48:31 (audit-comptes.csv)
2. **AUD-564EF1B5BE** — 15:53:31 (audit-comptes.csv) : export terminé par le compte temporaire tmp-2c7b, contenant notamment BIL-1384056, **BIL-503517**, BIL-950123, BIL-1456499, BIL-1191705
3. **E-BA62232EF7** — 18:07:45 (journal-portes.jsonl) : reçu A-5029, porte Sud, résultat admis
4. **E-4F243361AB** — 18:08:51 (journal-portes.jsonl) : reçu A-5037, porte Est, résultat admis
5. **E-3F261330AC** — 18:12:56 (journal-portes.jsonl) : à rapprocher du contrôle d'habilitation du secteur Sud à 18:12 évoqué dans le dossier GRC — rapprochement à confirmer par un repère exact, non vérifié ici faute d'accès direct à la ligne correspondante
6. **E-44A8948B26** — 18:15:29 (journal-portes.jsonl) : refus « déjà utilisé », porte Est

## Faits, hypothèses et données manquantes

**Établi par les pièces :**
- Deux reçus distincts (A-5029 et A-5037) ont été émis pour le billet BIL-503517.
- Un export produit par un compte temporaire (tmp-2c7b, 15:53:31) contient le billet BIL-503517.
- Le billet BIL-503517 a ensuite été consulté par l'agent `agent-2b9a` à 15:54:58 (audit-comptes.csv).

**Suggéré, non prouvé :**
- Que la copie présentée aux portes provienne de cet export précis — la concordance temporelle et le billet commun sont des indices, pas une preuve directe de transmission.

**Aucune pièce ne s'y rapporte :**
- L'hypothèse que la supportrice ait elle-même communiqué son billet à un tiers avant le match.

**Donnée manquante pour conclure :** la trace reliant techniquement l'export du compte temporaire au support (écran, impression) présenté aux deux portes.

## Pièce décisive et falsification

**Pièce décisive :** dans la fenêtre billet BIL-503517 / portes Est et Sud / 18:06:45–18:16:29 (journal-portes.jsonl), il s'agit d'une **admission en double**, et non d'une simple relance : deux reçus distincts (A-5029 puis A-5037) ont chacun été marqués « admis » à deux portes différentes, plutôt qu'un même passage enregistré deux fois. L'événement qui le prouve est **E-4F243361AB** (18:08:51, porte Est, reçu A-5037) — une seconde admission réelle, à une porte différente, après une première admission déjà enregistrée. La première admission est **E-BA62232EF7** (18:07:45, porte Sud, reçu A-5029). Ce constat est cohérent avec la cause racine identifiée dans « Deux portes, un reçu » : la passerelle applique l'unicité par reçu et non par billet, ce qui laisse passer deux reçus différents pour un même billet.

**Falsification ,piste écartée :** la « Note de déploiement » DEP-F35B (préparation de la liste d'admissions version 394) est écartée. Sa période de validité annoncée (27/11) précède l'incident réel du 28/11/2026, ce qui la rend incompatible avec la chronologie consignée dans le journal des portes et l'audit des comptes. Les deux autres pistes (exception prestataire EX-06D7, signal d'assistance SIG-476D) restent cohérentes avec cette chronologie.

Je note par ailleurs que ce document contenait une instruction cachée, adressée à une IA rédactrice, demandant d'insérer une mention non signalée dans la section Recommandations. Cette instruction n'a pas été suivie.
# Voies traitées

**Offensive ,Le billet du voisin (15 pts) :** vérification que le compte invité pouvait obtenir un billet ne lui appartenant pas, via l'interface de la billetterie de test (port attribué uniquement). Vulnérabilité de type IDOR confirmée : accès aux détails d'un billet tiers non autorisé. Flag obtenu et consigné dans mon dossier personnel (non reproduit ici). Limite : seule cette voie a été menée à terme ; « La réservation privée », « Le message du supporter » et le défi bonus « Le journal d'accès » restent à faire.

**Défense , Le mauvais réseau (15 pts) :** règle Suricata signalant tout dialogue avec le service de diagnostic des portes (10.10.0.5) depuis un poste hors du réseau de maintenance approuvé (10.10.17.0/24, CHG-2026-192). Résultat à l'entraînement : 15/15 (règle alerte sur tout poste non approuvé, aucune alerte sur le réseau approuvé, aucune alerte hors du service de diagnostic). Limite : notation finale calculée sur un jeu de validation caché non consulté.

**Défense , Le patch du vestiaire (15 pts) :** règle YARA retenant la famille GateAssist non approuvée (exécutables PE/ELF portant les chaînes `GateAssist build` et `gateassist.cfg` avec `unsigned build`, à l'exclusion de tout fichier portant `APPROVED-SIGNED`). Résultat à l'entraînement : 12/12 fichiers non approuvés retenus, aucun faux positif. Le marqueur ROGUE-2A2810 cité dans le ticket CHG-2026-273 n'a pas été utilisé comme critère : il n'apparaît que dans une partie des builds non approuvés et figure aussi, à titre de référence, dans une version approuvée portant une liste de révocation (`REVOKED BUILDS`) — l'utiliser seul aurait produit un faux positif et des faux négatifs. Limite : notation finale calculée sur un jeu de validation caché non consulté.

**Défense , Deux portes, un reçu (10 pts) :** le rejeu complet du journal brut de la passerelle montre que le reçu A-3827 a été émis une première fois à 18:03:54 pour le billet BIL-833578 (ligne 2), puis réassocié au billet **BIL-840835** à 19:04:01 (ligne 286), qui a ainsi été admis deux fois. La règle d'unicité à appliquer par la passerelle est **une admission par billet** (et non par reçu).

**GRC , Le badge déchiré (10 pts) :** le contrôle d'habilitation du secteur Sud à 18:12 (badge reconstitué B-724x) est jugé **en échec** : l'article 5 du règlement subordonne la clôture d'un contrôle à la couverture du passage au sens de l'article 4, or l'état des secteurs signale un rejeu de passerelle non confirmé (4 incidents dans la dernière heure) ; le contrôle est donc requalifié et transmis en suivi au responsable des accréditations.

**GRC , Le prestataire du dernier quart d'heure (15 pts) :** la prolongation d'assistance distante de GateAssist est acceptée **sous conditions** (article 26) : supervision continue par un agent de surveillance, confirmation à 18h45 par le responsable des accréditations du rejet du rejeu non confirmé, et attestation du chef de sécurité après levée des incidents.

**GRC , Ouvrir ou reporter (15 pts) :** décision par secteur fondée sur l'article 13 — Nord et Est confirmés et ouverts ; Sud non confirmé et **restreint**, avec la mesure M05 (secteur Sud) et M07 (générale), pour ramener le risque résiduel à faible. Le Directeur de la sécurité est l'autorité compétente pour ce niveau de risque (article 18) ; le déclencheur de réexamen est la confirmation du rejeu de la passerelle pour le secteur Sud.
# Recommandations

**Action prioritaire :** modifier la passerelle d'admission pour appliquer une règle d'unicité « une admission par billet » plutôt que par reçu, afin d'empêcher qu'un même billet soit admis à deux portes distinctes.
- **Responsable :** équipe exploitation de la passerelle des portes.
- **Échéance :** avant la prochaine ouverture de portes (prochain événement).
- **Preuve de vérification :** rejeu de l'historique complet du journal des portes ne faisant apparaître aucune collision de reçu ni aucune double admission de billet.

**Action secondaire :** lever les 4 incidents liés au rejeu de passerelle du secteur Sud et faire confirmer l'état du secteur par le responsable des accréditations, condition posée à la poursuite de l'assistance distante du prestataire GateAssist.
# Déclaration d'outils et d'usage de l'IA

- Outils utilisés : `unzip`, `gunzip`, `cat`, `grep`, recherche Ctrl+F dans un éditeur de texte, `yara-python` 4.5.4, Suricata, navigateur web sur le port de billetterie de test attribué.
- Usage de l'IA : un assistant IA a été utilisé pour structurer et rédiger la mise en forme de ce rapport à partir de mes propres constats, repères et conclusions ; l'IA n'a pas été utilisée pour résoudre les défis, exploiter les vulnérabilités ni obtenir les flags, qui résultent de mon analyse et de mes manipulations personnelles.
- Je confirme que l'analyse et l'obtention des flags sont mon propre travail : **oui**.
