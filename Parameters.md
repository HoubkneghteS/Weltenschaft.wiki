All parameters and settings related to the terrain generation of Weltenschaft are stored in the `params` object. Params are saved to the `params.json` file.

## Structure
| Item             |Type             | Default  | Description |
|------------------|-----------------|----------|-------------|
| `resolution`     | Number          | 256      | Resolution of terrain array (n * n) |
| `hilliness`      | Number          | 30       | Amplitude of the elevation heightmap |
| `humidityRange`  | Number          | 6        | Amplitude for the humidity heightmap |
| `seaLevel`       | Number          | 0        | Sea level for terrain |
| `baseElevation`  | Number          | 0        | Baseline for elevation |
| `baseHumidity`   | Number          | 50       | Baseline for humidity |
| `biomeScale`     | Number          | 155      | Scale of humidity-based biomes |
| `landScale`      | Number          | 100      | Scale for landforms |
| `granularScale`  | Number          | 0.03     | Size of granular octave relative to the land and biomeScale |
| `drawMode`       | String          | `normal` | Valid values: `normal`, `heightmap`, `humidity`, `absolute` |
| `roundFactor`    | Number          | 10       | To which decimal place terrain array values are rounded|
| `waterDrawRate`  | Number          | 700      | How fast water is redrawn |
| `retainParams`   | Boolean         | true     | Whether params are saved and loaded to the JSON file. If they aren't the defaults will be used.|
| `generateStructures` | Boolean     | true     | Whether structures will generate (0.4.3+) |
| `structureOffset`    | Number      | 0.5      | How far structures can be moved in the x and y direction upon generation. |
| `structureWeights`   | Object      | See structure weights table | This determines the spawn rate of various structures. A value of 0 means the structure won't spawn and a value of 1 means a structure will spawn always given the correct circumstances|

### `structureWeights` Object

| Item             | Default  | Description |
|------------------|----------|-------------|
|`cactus`          | 0.0071   | Spawnrate of cacti in deserts and savannahs |
|`cactusDry`       | 0.0012   | Spawnrate of cacti in dry deserts |

## Setting
Most params can be changed in the settings window which is brought up with `Ctrl+E`. Some of these settings can only be found in the advanced settings submenu, however, and some are not in this window at all. These can only be changed by the console or changing `params.json`.