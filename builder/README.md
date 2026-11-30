# cartes-multicouches-builder

Génère des pages HTML [PyScript](https://pyscript.net) qui construisent des cartes
[`cartes_multicouches`](../README.md) dans le navigateur à partir d'un fichier Excel
(sélecteur de feuille/colonnes, entrées texte facultatives, bouton « Construire »,
export HTML de la carte).

Sous-projet du dépôt `cartes_multicouches` (workspace uv), **non inclus dans son wheel**.
Il embarque ce wheel dans les pages générées.

```bash
uv sync --group dev                      # installe cartes_builder dans le workspace
pip install "git+https://github.com/efbulle/cartes_multicouches#subdirectory=builder"  # autre projet
```

## Usage

```python
from cartes_builder import Dataset, gen_carte


def macarte(xl, feuille, tronloc, attribution_config):
    df = pd.read_excel(xl, sheet_name=feuille)
    gdf = ajoute_geo(
        df,
        tronloc,
        on="code_ligne",
        pk_lbls=("pkmd", "pkmf"),
        tronloc_pk_lbls=("pkmd", "pkmf"),
        pk_unit_m=1000.0,
    )
    return CarteDynMulti(...)


gen_carte(
    macarte,
    "output/carte.html",
    datasets={"tronloc": Dataset("data/tronloc.parquet")},
    select={"Feuille": "xl_sheetnames"},
    repo_dir="../cartes_multicouches",  # ou wheel_path=...
)
```

- Les paramètres finaux de `macarte` nommés comme une clé de `datasets`, `attribution_config`
  ou `tile_provider_api_key` sont fournis par la page ; les autres reçoivent, dans l'ordre,
  les valeurs déclarées dans `select` (`"xl_sheetnames"`, `"xl_cols"`, `"text"` ou une liste
  de choix). `select` est obligatoire et doit déclarer `"xl_sheetnames"` (la feuille Excel) ;
  les autres contrôles sont facultatifs. `"text"` affiche une entrée libre vide au départ.
  La valeur peut par exemple servir au titre :

  ```python
  def macarte(xl, feuille, titre):
      ...
      return CarteDynMulti(..., map_config=MapConfig(title=titre))


  gen_carte(
      macarte,
      ...,
      select={"Feuille": "xl_sheetnames", "Titre de la carte": "text"},
  )
  ```
- `macarte` est copiée dans la page : elle ne peut utiliser que ses arguments, les noms
  importés par la page (`cartes_multicouches`, `pd`, `gpd`...) et les fonctions des modules
  injectés (`geoloc_modules`, par défaut `cartes_builder.geoloc.ajoute_geo`).

## Configuration JSON et données complémentaires

Indépendamment du parcours `macarte`, chaque page générée propose :

- **« Données complémentaires »** : chargement de plusieurs fichiers xlsx/csv
  additionnels, désignés dans la configuration par leur nom (sans extension) ;
- **« Charger une configuration (JSON) »** : une spec interprétée par le module
  `cartes_builder.spec` (injecté par défaut), qui construit la carte via
  `carte_from_spec` — multi-couches, multi-fichiers et multi-référentiels,
  sans passer par les sélecteurs. Le format est documenté en tête de
  `src/cartes_builder/spec.py` ; les référentiels y sont déclarés par nom et
  s'appuient sur les jeux de données de la page (`datasets` de `gen_carte`).

Sans configuration chargée, le comportement des pages est inchangé.

## Conversions de PK optionnelles

Pour utiliser `pktools` dans `macarte`, fournir explicitement le chemin d'une wheel
locale compatible avec Pyodide et importer les fonctions dans `macarte` :

```python
def macarte(xl, feuille):
    from pktools.pandas import ext_to_m

    df = pd.read_excel(xl, sheet_name=feuille)
    df["pk_m"] = ext_to_m(df["pk_externe"])
    # Construire et retourner la carte à partir de df.
    return ...


gen_carte(
    macarte,
    "output/carte.html",
    select={"Feuille": "xl_sheetnames"},
    repo_dir="../cartes_multicouches",
    pktools_wheel_path="dist/pktools-0.12.0-py3-none-any.whl",
)
```

Le chemin `pktools_wheel_path` est distinct de `wheel_path`, réservé à
`cartes_multicouches`. La wheel pktools est embarquée en mode autonome ou copiée
dans les assets en mode non autonome. Sans elle, aucune installation de pktools
n'est effectuée. L'interface `pktools.pandas` utilise pandas, déjà chargé par la
page ; l'interface Polars n'est pas fournie. Cette option ne modifie pas le
parcours de configuration JSON. Les erreurs de conversion sont affichées dans la
page avec leur détail.

## Deux modes

|                                | `standalone=True` (défaut)            | `standalone=False`             |
| ------------------------------ | ------------------------------------- | ------------------------------ |
| Wheel et données               | embarqués en base64 (un seul fichier) | `assets/` chargé par `pyfetch` |
| Serveur nécessaire             | non                                   | oui (GitHub Pages...)          |
| Jeux `private=True`, clé d'API | acceptés                              | **refusés**                    |

Les jeux « geo » sont arrondis à 0,1 m et compressés (gzip) pour limiter le poids.

## Référentiel public et unités

`cartes_builder.data.download_and_prepare_tronloc` construit, depuis les
[PK OpenData SNCF](https://github.com/nicolaswurtz/extras-opendata-sncf-reseau) (ODbL),
un GeoDataFrame EPSG:3857 : `code_ligne` (entier), `pkmd`, `pkmf` en **kilomètres**.
`ajoute_geo` joint sur `on` et suppose des PK de même unité dans les deux tables ;
`pk_unit_m` (1000 pour des km) sert à dimensionner la fenêtre des PK ponctuels.

## Usage privé

Référentiel ad hoc + clé d'API : voir [`examples/private_builder.py`](examples/private_builder.py).
Le fichier produit contient données et clé en clair : le diffuser seulement en interne et
restreindre la clé côté fournisseur (domaines autorisés).

## Démonstration

`scripts/build_demo.py` génère `docs/builder/` (applications PyScript légères et version
autoportante) et la page d'accueil du site `docs/index.html`, avec des tuiles sans clé
(`Esri.WorldGrayCanvas`). La carte Bokeh classique est `docs/carte.html`
(`examples/example_gares.py`.
