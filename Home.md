## Roadmap

### Feature Todo

- Formula calculation engine (issue #65)
- Remove rows and columns (just initialized issue #77)
- Conditional formatting support (just initialized issue #75)
- Encryption support (issue #199)
- Pivot Table support (issue #40)
- Set multiline texts to cells support (issue #69)
- VBA Script support
- Complex chart style support
- Unit test assert equal with the result
- Object Linking and Embedding (OLE) format support (#44)
- Set Accounting number format currently (#189)
- Remove Data Validation support (#348)

### Optimization

Improve performance, in order to ensure the compatibility of some complex patterns currently(charts, table, formula, pivot and etc.), Excelize does a lot of checks, that will be impacted on performance, generates large files will be very slow. To resolve this problem, I think can be added a fast mode, in fast mode will skip some compatibility check step, and the user should be known just operate on simple XLSX when using Excelize in this mode. If you have some suggestions and questions, welcome to talk to me.

## Working with Memory and Performance

### Performance Figures

The performance figures below show execution time and memory usage for worksheets of size `N` rows x `50` columns with a 50/50 mixture of strings and numbers. The figures are taken from an arbitrary, mid-range, machine (OS: macOS High Sierra version 10.13.4, CPU: 1.8GHz Intel Core i5, RAM: 8 GB 1600 MHz DDR3, SSD: 120GB, Golang Version: `go1.10.2 darwin/amd64`, Commit: [`d96440e`](https://github.com/360EntSecGroup-Skylar/excelize/tree/d96440edc480976e3ec48958c68e67f7a506ad32)). Specific figures will vary from machine to machine but the trends should be the same.

Rows|Columns|Time (s) - Preferentially Insert Rows|Time (s) - Preferentially Insert Columns|Memory (MB)
---|---|---|---|---
200|50|0.05|0.05|10.0
400|50|0.09|0.09|11.0
800|50|0.15|0.18|20.7
1600|50|0.37|0.42|36.1
3200|50|0.68|1.01|46.1
6400|50|1.34|3.36|136.9
12800|50|2.64|11.76|305.1