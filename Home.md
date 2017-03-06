## Roadmap

### Feature Todo

- ~~Create merge cell support~~
- ~~Insert picture into excel cell support~~
- ~~Add hyperlink support~~
- Add comments for cell support
- ~~Set cell formula support~~
- ~~Set sheet name support~~
- ~~Set column width support~~
- Set text in cell and column align support
- ~~~Set cell border support~~~
- Set cell background color support
- ~~Set Sheet background image support~~

### Optimization

Improve performance, in order to ensure the compatibility of some complex patterns currently(charts, table, formula, pivot and etc.), Excelize do a lot of checks, that will be impacted on performance, generates large files will be very slow. To resolve this problem, I think can be added a fast mode, in fast mode will skip some compatibility check step, and user should be known just operate on simple XLSX when use Excelize in this mode. If you have some suggestions and questions, welcome to talk to me.