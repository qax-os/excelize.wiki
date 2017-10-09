## Roadmap

### Feature Todo

- Formula calculation engine (issue #65)
- Remove rows and columns (issue #77)
- Conditional formatting support (issue #75)
- Pivot Table support (issue #40)
- Set multiline texts to cells support (issue #69)
- Data validation support
- VBA Script support
- Complex chart style support
- Unit test assert equal with result

### Optimization

Improve performance, in order to ensure the compatibility of some complex patterns currently(charts, table, formula, pivot and etc.), Excelize do a lot of checks, that will be impacted on performance, generates large files will be very slow. To resolve this problem, I think can be added a fast mode, in fast mode will skip some compatibility check step, and user should be known just operate on simple XLSX when use Excelize in this mode. If you have some suggestions and questions, welcome to talk to me.

## Working with Memory and Performance

### Performance Figures

The performance figures below show execution time and memory usage for worksheets of size `N` rows x `50` columns with a 50/50 mixture of strings and numbers. The figures are taken from an arbitrary, mid-range, machine (OS: macOS Sierra version 10.12.6, CPU: 3.4GHz Intel Core i5, RAM: 16 GB 1600 MHz DDR3, HDD: 1TB 7200RPM, Golang Version: 1.8.3, Commit: [961996a](https://github.com/360EntSecGroup-Skylar/excelize/tree/961996a8132eda8671d2de45fe21bfeb43866752)). Specific figures will vary from machine to machine but the trends should be the same.

Rows|Columns|Time (s) - Preferentially Insert Rows|Time (s) - Preferentially Insert Columns|Memory (MB)
---|---|---|---|---
200|50|0.22|0.23|7.8
400|50|0.49|0.50|13.5
800|50|1.02|1.09|22.2
1600|50|2.25|2.45|42.9
3200|50|5.30|6.58|83.0
6400|50|13.34|18.98|178.9
12800|50|37.32|57.83|362.3