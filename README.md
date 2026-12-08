# pokecards-catalog

Pokémon TCG card catalog used by the Pokecards iOS app (Realm file, English + French).

Each [release](../../releases) contains:

| File | Content |
| --- | --- |
| `catalog.json` | Version, schema version, SHA-256 and size of the Realm file, set and card counts |
| `cards_db.realm` | The catalog itself |
| `cards_db.manifest.json` | Readable list of sets with their card counts |

The app reads `releases/latest/download/catalog.json` at most once a day and downloads the Realm file only when it is newer than the one it has.

Releases are published automatically every week by a workflow in the (private) Pokecards repository. Do not edit releases by hand.

Card data comes from [TCGdex](https://tcgdex.dev) ([cards-database](https://github.com/tcgdex/cards-database), MIT). Pokémon and Pokémon TCG are trademarks of Nintendo, Creatures and GAME FREAK; this project is not affiliated with them.
