# Encadrement des loyers — données ouvertes (France)

Une **agrégation ouverte et réutilisable** des barèmes d'encadrement des loyers
(loyer de référence, majoré, minoré) des villes françaises concernées, dans des
formats simples à réutiliser : **CSV**, **JSON**, **GeoJSON**.

L'encadrement des loyers existe dans plusieurs agglomérations, mais les données sont
publiées de façon **hétérogène** (un portail open data par-ci, un simple PDF d'arrêté
par-là) et il n'existe pas de jeu unifié. Ce dépôt rassemble, quand la source le permet,
ces barèmes sous une forme homogène.

> ⚠️ **Ce jeu de données n'est PAS officiel.** La seule référence juridiquement
> opposable est l'**arrêté préfectoral** de chaque agglomération. Ces fichiers sont une
> compilation de données publiques, fournie à titre informatif, **sans garantie**
> d'exactitude ni d'exhaustivité. Vérifiez toujours auprès de la source officielle
> (colonne `source` de chaque ligne) avant tout usage engageant.

C'est un travail modeste : on ne remplace pas les administrations, on rend simplement
réutilisable une donnée publique qui ne l'était pas partout. Merci aux collectivités qui
publient ces données en open data.

> 📅 **Changement du 22/12/2026 : choisissez la ligne par date, plus par `year`.** Chaque
> barème porte maintenant `valid_from` et `valid_to`, et le fichier contient des loyers
> **pas encore applicables** (Grenoble, au 01/01/2027). Garder le plus grand `year`, comme
> ce README le conseillait, donne donc un mauvais plafond. Voir « Trouver le barème en vigueur ».

## Couverture actuelle

| Agglomération | Millésime | Secteurs/zones | Barèmes | Source |
|---|---|---|---|---|
| **Paris** | 2025, **2026** | 80 | 2 560 par millésime | 2025 : [opendata.paris.fr](https://opendata.paris.fr/explore/dataset/logement-encadrement-des-loyers/) ; 2026 : arrêté préfectoral IDF-2026-06-12-00003 du 12/06/2026 (effet 01/07/2026), relu dans le PDF, le portail n'ayant pas encore publié |
| **Métropole de Lyon** (Lyon + Villeurbanne) | 2025-2026, **2026-2027** | 233 | 9 320 par millésime | [data.grandlyon.com](https://data.grandlyon.com/portail/fr/recherche?q=encadrement%20des%20loyers) (2026-2027 : effet 01/11/2026) |
| **Montpellier** | 2026 | 93 | 3 720 | Arrêté préfectoral DDTM34-2026-06-17135 du 09/06/2026, prorogé le 23/11/2026 (valable jusqu'au 30/06/2027) ; géométrie IRIS [IGN](https://geoservices.ign.fr/) |
| **Est Ensemble** (93 : Montreuil, Bagnolet, Bondy, Bobigny, Pantin, Noisy-le-Sec, Romainville, Les Lilas, Le Pré-Saint-Gervais) | 2026 | 10 | 640 | [DRIHL Île-de-France](http://www.referenceloyer.drihl.ile-de-france.developpement-durable.gouv.fr/) (arrêté IDF-2026-04-28-00032 du 28/04/2026, effet 01/06/2026, prorogé le 23/11/2026 jusqu'au 31/05/2027) |
| **Plaine Commune** (93 : Saint-Denis, Aubervilliers, Épinay-sur-Seine, La Courneuve, L'Île-Saint-Denis, Pierrefitte-sur-Seine, Saint-Ouen-sur-Seine, Stains, Villetaneuse) | 2026 | 10 | 640 | [DRIHL Île-de-France](http://www.referenceloyer.drihl.ile-de-france.developpement-durable.gouv.fr/) (arrêté IDF-2026-04-28-00033 du 28/04/2026, effet 01/06/2026, prorogé le 23/11/2026 jusqu'au 31/05/2027) |
| **Lille** (avec ses communes associées Hellemmes et Lomme : un seul code INSEE, 59350) | 2026 | 110 | 3 520 | Arrêté préfectoral, via l'application cartographique du [simulateur public](https://encadrement-loyers.lille.fr/) ⚠️ |
| **Bordeaux** | 2026 | 4 | 256 | Arrêté préfectoral du 06/07/2026, prorogé le 24/11/2026 (valable jusqu'au 14/07/2027), via l'application du [simulateur public](https://simulateur-loyer.bordeaux-metropole.fr/) ⚠️ |
| **Pays Basque** (24 communes : Bayonne, Biarritz, Anglet, Saint-Jean-de-Luz, Hendaye…) | 2025-2026 (`year` = 2026), **2026-2027** (`year` = 2027) | 79 | 5 056 par millésime | 2025-2026 : simulateur public ; 2026-2027 : [arrêté préfectoral n° 64-2026-11-24-00008](https://www.communaute-paysbasque.fr/logement-et-urbanisme/lencadrement-des-loyers) (effet 25/11/2026), relu dans le PDF ; zonage via l'application du [simulateur public](https://geobasque.communaute-paysbasque.fr/) ⚠️ |
| **Grenoble-Alpes Métropole** — *20 communes sur 21* | **2026**, 2027 (à partir du 01/01/2027) | 67 | 2 144 par millésime | 2026 : arrêté préfectoral du 06/01/2026 ; 2027 : arrêté préfectoral n° 38-2026-11-24-00026 du 24/11/2026 ; contours communaux et IRIS [IGN](https://geo.api.gouv.fr/) ⚠️ zonage inféré pour 7 communes |
| **Total** (tous millésimes) | | **686** | **46 936** | |

⚠️ **Les lignes marquées d'un ⚠️ ne proviennent PAS d'un jeu de données publié.** Ces
agglomérations n'ouvrent plus (ou n'ont jamais ouvert) leur barème en open data : les
valeurs ont été relevées sur l'API applicative de leur simulateur public, sans
authentification. La donnée est réglementaire et l'accès est public, mais **il n'y a ni
licence, ni contrat, ni garantie de stabilité**. Nous documentons une absence, nous ne la
remplaçons pas — une republication officielle par ces collectivités reste souhaitable, et
nous l'avons demandée.

⚠️ **Grenoble : 13 communes exactes, 7 inférées, 1 absente.** L'arrêté couvre 21
communes : 13 en totalité et 8 partiellement (dont Grenoble même, découpée en deux zones).
Pour les 13 premières, la commune entière est encadrée et son contour administratif
suffit. Pour les partielles, le découpage n'est publié que sous forme d'atlas raster : leur
zone a été établie **par IRIS**, en croisant deux sources indépendantes (le simulateur
officiel de la Métropole et la carte géoréférencée de l'arrêté de 2026), et seuls les IRIS où elles
concordent sont retenus. La carte de l'arrêté 2027 classe les 136 IRIS étudiés de la même façon — colonne `zonage_source` = `ZONAGE INFÉRÉ`. Les IRIS où elles
divergent sont exclus, et **Fontaine** n'a aucun IRIS retenu : mieux vaut ne rien dire
qu'inventer un plafond légal.

⚠️ **Durée du dispositif.** L'expérimentation nationale (loi ELAN, art. 140) devait
s'éteindre en novembre 2026. La **loi n° 2026-1072 du 21 novembre 2026** la prolonge de deux
ans, **jusqu'en novembre 2028**, pour les communes déjà encadrées et sans extension à de
nouveaux territoires. Les préfets ont prorogé leurs arrêtés le 23/11/2026, chacun selon son
propre calendrier annuel : il n'y a pas de date commune (voir « Provenance & mises à jour »).

## Interroger une adresse (API)

Pour ne pas manipuler les fichiers, la même donnée est servie par une API ouverte, sans
clé ni inscription, sous la même licence :

```bash
curl "https://logio.immo/api/public/encadrement?lat=48.8462&lon=2.3372"
```

Elle rend le secteur de l'adresse et son barème en vigueur aujourd'hui, avec ses dates de
validité et son arrêté (`regulated: false` hors zone encadrée). Pour un autre jour, par
exemple la signature du bail, ajoutez `&date=2026-03-15`. Limite : 60 requêtes par heure et par IP, annoncée dans les en-têtes
`X-RateLimit-*` de chaque réponse. Pour un usage soutenu, écrivez à `contact@logio.immo`.

Présentation, démo sur une adresse, couverture et fraîcheur des barèmes :
**https://logio.immo/encadrement-des-loyers/api**

## Fichiers

- **`data/baremes.csv`** / **`data/baremes.json`** — le barème, une ligne par
  (secteur × nombre de pièces × époque de construction × meublé/nu × type de bien × millésime).
- **`data/zones.geojson`** — la géométrie des secteurs (polygones) pour localiser une
  adresse dans le bon secteur (point-dans-polygone).

### Trouver le barème en vigueur

Pour un jour donné, gardez les lignes où `valid_from` ≤ jour, et où `valid_to` est vide ou
≥ jour. Il reste une seule ligne par cas.

```python
import pandas as pd

jour = "2026-12-22"  # date de signature du bail
b = pd.read_csv("data/baremes.csv", dtype={"insee_code": str, "secteur_id": str})
en_vigueur = b[(b.valid_from <= jour) & (b.valid_to.isna() | (b.valid_to >= jour))]
```

Aucune ligne pour ce jour ? Soit la date précède notre premier barème (l'historique est
court : seuls Paris, Lyon et le Pays Basque ont l'année précédente), soit l'arrêté a expiré
sans que nous ayons repris le suivant. Cela ne veut pas dire que le secteur n'était pas encadré.

### Schéma `baremes`

| Colonne | Description |
|---|---|
| `commune` | Nom de la commune / arrondissement |
| `insee_code` | Code INSEE de la commune/arrondissement |
| `secteur_id` | Identifiant du secteur/quartier/IRIS (selon la source). ⚠️ **Unique seulement au sein d'une commune** : le même identifiant sert dans plusieurs communes (87 cas, par ex. `A` dans 13 communes de Grenoble). Joindre avec `zones.geojson` sur le **couple (`insee_code`, `secteur_id`)**, jamais sur `secteur_id` seul |
| `label` | Libellé lisible du secteur |
| `rooms` | Nombre de pièces (`1`, `2`, `3`, `4` = « 4 et plus ») |
| `epoch` | Époque de construction : `<1946`, `1946-1970`, `1971-1990`, `>1990`, `1991-2005`, `>2005` (selon la ville) |
| `furnished` | Meublé (`true`) ou nu (`false`) |
| `dwelling_type` | Type de bien : `appartement`, `maison`, ou vide (grille unique valant pour les deux, ex. Paris/Lyon/Montpellier) |
| `source` | Provenance des VALEURS du barème (arrêté, portail open data, API applicative…) et licence, tracée par ligne |
| `zonage_source` | Provenance de la GÉOMÉTRIE, distincte de la précédente. ⚠️ Contient `ZONAGE INFÉRÉ` pour les 54 IRIS des communes partiellement encadrées de Grenoble : leur zone n'est publiée nulle part et a été établie en croisant deux sources indépendantes (le simulateur officiel de la Métropole et la carte géoréférencée de l'arrêté), en ne retenant que les IRIS où elles concordent. Ne pas la confondre avec une couche officielle |
| `ref_minore` | Loyer de référence minoré (€/m²/mois, hors charges) |
| `ref_median` | Loyer de référence (médian) |
| `ref_majore` | **Loyer de référence majoré = le plafond légal** (€/m²/mois, hors charges) |
| `year` | Millésime du barème, selon le libellé de la source : Lyon « 2026-2027 » → `2026`, mais Pays Basque 2026-2027 → `2027`. ⚠️ C'est une étiquette, pas une date : utiliser `valid_from` et `valid_to` |
| `valid_from` | **Premier jour d'application** (`AAAA-MM-JJ`). Peut être dans le futur |
| `valid_to` | **Dernier jour d'application**, inclus : la fin écrite dans l'arrêté, ou la veille du barème suivant si elle vient avant. Vide si aucune des deux n'est connue |
| `arrete_ref` | Arrêté qui fixe ce barème. Vide pour les barèmes 2025 de Paris et de Lyon |

### Schéma `zones.geojson` (`properties`)

| Propriété | Description |
|---|---|
| `commune`, `insee_code`, `secteur_id`, `label` | Comme dans `baremes` ; clé de jointure = (`insee_code`, `secteur_id`) |
| `effective_from` | Date d'effet du barème **en vigueur le jour de l'export** (`AAAA-MM-JJ` ; c'était un horodatage jusqu'au 21/12/2026) |
| `effective_to` | **Dernier jour d'application** (inclus, `AAAA-MM-JJ`) de ce barème, par la même règle que `valid_to` ; `null` si la fin n'est pas connue (Pays Basque : l'arrêté n'en fixe pas). Une date passée signifie que l'arrêté a **expiré** : le barème reste le dernier publié, mais n'a plus de base juridique |
| `arrete_ref` | Référence de l'arrêté de ce barème |
| `source` | Provenance de la géométrie |

## Licence

Les données proviennent de sources publiques diffusées sous **Licence Ouverte / Open
Licence 2.0 (Etalab)** ; les arrêtés préfectoraux sont des actes publics librement
reproductibles. Cette compilation est redistribuée sous la même **[Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/)**.
Attribution demandée : *Ville de Paris*, *Métropole de Lyon*, *Préfecture de l'Hérault (DDTM34)*, *DRIHL Île-de-France*, *Ville de Lille / ADIL du Nord*, *Bordeaux Métropole / Préfecture de la Gironde*, *Communauté d'agglomération Pays Basque*, *Préfecture de l'Isère / Grenoble-Alpes Métropole*, *IGN*, et ce dépôt.

## Provenance & mises à jour

Compilé à partir des sources officielles listées ci-dessus, normalisé dans un schéma
commun. Chaque ligne porte sa `source` et son `year`. Chaque nouvel arrêté est
repris à la main, y compris pour Paris et Lyon : le 2026-11-20, le portail de Paris
avait cinq mois de retard sur l'arrêté. Les anciens
barèmes de Paris, de Lyon, du Pays Basque et de Grenoble restent dans le fichier, avec leurs dates.

**État des arrêtés au 2026-12-22** (vérifié dans les arrêtés publiés) :

| Territoire | Fin de validité de l'arrêté repris |
|---|---|
| Paris | 30/06/2027 (prorogé le 23/11/2026) |
| Lyon + Villeurbanne | 31/10/2027 (arrêté du 23/10/2026, prorogé le 23/11/2026) |
| Lille | 31/03/2027 (prorogé le 23/11/2026) |
| Montpellier | 30/06/2027 (prorogé le 23/11/2026) |
| Est Ensemble, Plaine Commune | 31/05/2027 (prorogés le 23/11/2026) |
| Grenoble-Alpes Métropole | 31/12/2026, puis fin non fixée pour les loyers du 01/01/2027 (arrêté n° 38-2026-11-24-00026), déjà dans le fichier |
| Bordeaux | 14/07/2027 (prorogé le 24/11/2026) |
| Pays Basque | non fixée par l'arrêté du 24/11/2026 (effet 25/11/2026) |

Ces dates sont aussi dans `baremes` (`valid_to`) et `zones.geojson` (`effective_to`), lisibles par machine. Seul l'arrêté en vigueur fait foi. L'API (`/api/public/encadrement/couverture`) donne ces
dates et un statut par territoire, mis à jour à chaque nouvel arrêté.

Maintenu par [Logio](https://logio.immo) — intelligence immobilière. Signalements et
contributions bienvenus via les *issues*.
