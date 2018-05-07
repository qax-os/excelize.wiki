## Roadmap

### Feature Todo

- Formula calculation engine (issue #65)
- Remove rows and columns (issue #77)
- Insert a row with a slice helper (issue #96 & #194)
- Conditional formatting support (issue #75)
- Encryption support (issue #199)
- Pivot Table support (issue #40)
- Set multiline texts to cells support (issue #69)
- Data validation support
- VBA Script support
- Complex chart style support
- Unit test assert equal with the result
- Object Linking and Embedding (OLE) format support (#44)

### Optimization

Improve performance, in order to ensure the compatibility of some complex patterns currently(charts, table, formula, pivot and etc.), Excelize does a lot of checks, that will be impacted on performance, generates large files will be very slow. To resolve this problem, I think can be added a fast mode, in fast mode will skip some compatibility check step, and the user should be known just operate on simple XLSX when using Excelize in this mode. If you have some suggestions and questions, welcome to talk to me.

## Working with Memory and Performance

### Performance Figures

The performance figures below show execution time and memory usage for worksheets of size `N` rows x `50` columns with a 50/50 mixture of strings and numbers. The figures are taken from an arbitrary, mid-range, machine (OS: macOS High Sierra version 10.13.4, CPU: 1.8GHz Intel Core i5, RAM: 8 GB 1600 MHz DDR3, SSD: 120GB, Golang Version: `go1.10.2 darwin/amd64`, Commit: [`038e342`](https://github.com/360EntSecGroup-Skylar/excelize/tree/038e34250f3ff827d85434b65cbba86a95724318)). Specific figures will vary from machine to machine but the trends should be the same.

Rows|Columns|Time (s) - Preferentially Insert Rows|Time (s) - Preferentially Insert Columns|Memory (MB)
---|---|---|---|---
200|50|0.08|0.07|10.0
400|50|0.15|0.17|11.0
800|50|0.33|0.28|20.7
1600|50|0.66|0.56|31.5
3200|50|1.59|1.16|63.3
6400|50|4.68|2.54|44.6
12800|50|15.01|5.01|317.2