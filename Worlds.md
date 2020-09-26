**Weltenschaft Worlds** use the `.ws` extension and the JSON format. In the program itself, the world is located in the `world` object.

## Structure
| Item         |Type             | Default          | Description |
|--------------|-----------------|------------------|-------------|
| `elevation`  | 2D Array        | Defaults to seed | The height of the area, and is an array of rows, and it determines the height biome (mountain, valley, etc) and whether water will generate in the area |
| `humidity`   | 2D Array        | Defaults to seed | Likewise an array of rows, and determines the humidity-based biome, such as desert or forest |
| `seaLevel`   | Number          | 0                | The height at which water will generate |
| `seed`       | Number or String| `Math.random()`  | The value that determines the generation of the world |
| `structures` | Array           | `[]`             | More about structures [here](https://github.com/HoubkneghteS/Weltenschaft/wiki/Structures)|

## Saving/Loading
When a file with the correct extension is loaded, Weltenschaft will attempt to parse the file as JSON. If successful, Weltenschaft will first attempt to search and repair the world file for missing data, such as a missing world seed. Once complete, this saved world will be loaded into the `world` object, and rendered.

Weltenschaft Worlds can be saved and opened with `Ctrl+S` and `Ctrl+O` respectively.