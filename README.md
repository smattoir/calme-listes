# Listes de Calme

Mises à jour des listes de filtres de Calme, une extension de navigateur qui bloque les publicités et les traceurs.

- `<version>.json` : ce qui a changé dans les listes depuis cette version de Calme. L’extension le télécharge seule,
  une fois par jour. Il n’y a rien à installer ici.
- Ces fichiers ne contiennent que des données, jamais de code.
- Chacun est signé. Calme refuse un fichier modifié, prévu pour une autre version, ou plus ancien que le sien.
- Un robot (`.github/workflows/listes.yml`) les prépare ici deux fois par jour, avec le programme de Calme. Si une version
  échoue à un contrôle, son fichier précédent reste en place. Les tickets sont ceux du robot.

*Daily filter list updates for the Calme ad blocker, signed and fetched by the extension itself. Data only, no code.*

Licence : [GPL-3.0](LICENSE). Sources et licences de chaque liste : [LICENCES.md](LICENCES.md).
