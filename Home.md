## Roadmap

### Feature Todo

- ~~Create merge cell support~~
- ~~Insert picture into excel cell support~~
- ~~Add hyperlink support~~
- Add comments for cell support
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

The performance figures below show execution time and memory usage for worksheets of size `N` rows x `50` columns with a 50/50 mixture of strings and numbers. The figures are taken from an arbitrary, mid-range, machine (OS: macOS Sierra version 10.12.3, CPU: 3.4GHz Intel Core i5, RAM: 16 GB 1600 MHz DDR3, HDD: 1TB 7200RPM, Golang Version: 1.8, Commit: [de6e075](https://github.com/Luxurioust/excelize/tree/de6e075713069bd71243930756ae6f707babf44e)). Specific figures will vary from machine to machine but the trends should be the same.

Rows|Columns|Time (s)|Memory (MB)
---|---|---|---
200|50|0.59|2.00
400|50|2.03|2.79
800|50|8.59|4.01
1600|50|38.80|10.22
3200|50|187.77|21.21
6400|50|824.40|45.99
12800|50|3959.68|83.12