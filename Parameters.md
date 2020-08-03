All parameters and settings related to the terrain generation of Weltenschaft are stored in the `params` object. More on this will be documented later.

## Structure
| Item             |Type             | Default  | Description |
|------------------|-----------------|----------|-------------|
| `resolution`     | Number          | 256      | resolution of terrain array (n * n) |
| `hilliness`      | Number          | 30       | amplitude of the elevation heightmap |
| `humidityRange`  | Number          | 6        | amplitude for the humidity heightmap |
| `seaLevel`       | Number          | 0        | sea level for terrain |
| `baseElevation`  | Number          | 0        | baseline for elevation |
| `baseHumidity`   | Number          | 50       | baseline for humidity |
| `biomeScale`     | Number          | 155      | scale of humidity-based biomes |
| `landScale`      | Number          | 100      | scale for landforms |
| `granularScale`  | Number          | 0.03     | size of granular octave relative to the land and biomeScale |
| `drawMode`       | String          | `normal` | valid values: normal, heightmap, humidity, absolute|
| `roundFactor`    | Number          | 10       | to which decimal place terrain array values are rounded|
| `waterDrawRate`  | Number          | 700      | how fast water is redrawn |