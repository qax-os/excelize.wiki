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

The performance figures below show execution time and memory usage for worksheets of size `N` rows x `50` columns with a 50/50 mixture of strings and numbers. The figures are taken from an arbitrary, mid-range, machine (OS: macOS High Sierra version 10.13, CPU: 3.4GHz Intel Core i5, RAM: 16 GB 1600 MHz DDR3, HDD: 1TB 7200RPM, Golang Version: `go1.9 darwin/amd64`, Commit: [`9b5b74d`](https://github.com/360EntSecGroup-Skylar/excelize/tree/9b5b74d4801f60daa580fd282ff9fa058bb03385)). Specific figures will vary from machine to machine but the trends should be the same.

Rows|Columns|Time (s) - Preferentially Insert Rows|Time (s) - Preferentially Insert Columns|Memory (MB)
---|---|---|---|---
200|50|0.04|0.04|13.3
400|50|0.07|0.08|18.9
800|50|0.13|0.14|25.2
1600|50|0.28|0.42|35.3
3200|50|0.72|1.25|69.3
6400|50|2.29|4.16|137.7
12800|50|7.99|14.50|356.2