## Roadmap

### Feature Todo

- Pivot Table support
- VBA Script support
- Complex chart style support
- ~~Create merge cell support~~
- ~~Insert picture into excel cell support~~
- ~~Add hyperlink support~~
- ~~Add comments for cell support~~
- ~~Set cell formula support~~
- ~~Set sheet name support~~
- ~~Set column width support~~
- ~~Set text in cell and column align support~~
- ~~Set cell border support~~
- ~~Set cell background color support~~
- ~~Set Sheet background image support~~

### Optimization

Improve performance, in order to ensure the compatibility of some complex patterns currently(charts, table, formula, pivot and etc.), Excelize do a lot of checks, that will be impacted on performance, generates large files will be very slow. To resolve this problem, I think can be added a fast mode, in fast mode will skip some compatibility check step, and user should be known just operate on simple XLSX when use Excelize in this mode. If you have some suggestions and questions, welcome to talk to me.

## Working with Memory and Performance

### Performance Figures

The performance figures below show execution time and memory usage for worksheets of size `N` rows x `50` columns with a 50/50 mixture of strings and numbers. The figures are taken from an arbitrary, mid-range, machine (OS: macOS Sierra version 10.12.5, CPU: 3.4GHz Intel Core i5, RAM: 16 GB 1600 MHz DDR3, HDD: 1TB 7200RPM, Golang Version: 1.8.3, Commit: [35841ca](https://github.com/Luxurioust/excelize/tree/35841caaf18b20af9e7b942ca8cbb7441f310382)). Specific figures will vary from machine to machine but the trends should be the same.

Rows|Columns|Time (s) - Preferentially Insert Rows|Time (s) - Preferentially Insert Columns|Memory (MB)
---|---|---|---|---
200|50|0.03|0.08|2.00
400|50|0.08|0.11|2.79
800|50|0.21|0.31|4.01
1600|50|0.61|1.00|10.22
3200|50|2.03|3.55|21.21
6400|50|7.70|13.42|45.99
12800|50|27.16|51.07|83.12