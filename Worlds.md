**Weltenschaft Worlds** use the `.ws` extension and the JSON format. In the program itself, the world is located in the `world` object.

## Structure
| Item         |Type             | Default          |
|--------------|-----------------|------------------|
| `elevation`  | 2D Array        | Defaults to seed |
| `humidity`   | 2D Array        | Defaults to seed |
| `seaLevel`   | Number          | 0                |
| `seed`       | Number or String| `Math.random()`  |
| `structures` | Array           | `[]`             |

### Description
* Elevation is the height of the area, and is an array of rows, and it determines the height biome (mountain, valley, etc) and whether water will generate in the area
* Humidity is also an array of rows, and determines the humidity-based biome, such as desert or forest
* SeaLevel is the height at which water will generate
* Seed is the value that determines the generation of the world
* Structures are not yet in Weltenschaft, but will be added as an array of objects

## Saving/Loading
When a file with the correct extension is loaded, Weltenschaft will attempt to parse the file as JSON. If successful, Weltenschaft will first attempt to search and repair the world file for missing data, such as a missing world seed. Once complete, this saved world will be loaded into the `world` object, and rendered.