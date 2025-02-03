We strongly believe in open source and provide interaction with a diverse community. Excelize aims to provide a welcoming experience to open source newcomers. We have three years of [Google Sommer of Code (GSoC)](https://summerofcode.withgoogle.com/) participation with great results. All of them are huge steps towards a well-usable research tool.

Participants will grow their technical, coding, and their open source experience. They will also receive a stipend by Google. Finally, participants will expand their professional network.

Below, there are some project ideas to serve as start what could be done within a GSoC project. First some links for some more background information.

### Links

* [GSoC timeline](https://developers.google.com/open-source/gsoc/timeline)
	* latest proposal deadline: April, 8th, 18:00 UTC
	* coding until: August, 25th, 18:00 UTC (can be extended under conditions)
* [GSoC stipends](https://developers.google.com/open-source/gsoc/help/student-stipends): starting at 750 USD, depending on the country.

(All summarized information is tentative. The definitive information is on the linked pages)

## Projects

### Add Stock Chart Support for Excelize

Excelize offers extensive charting capabilities, supporting 56 different types charts and combo chart of Excel to cater to a wide range of data visualization needs. Whether you're looking to create simple bar charts, complex multi-series line charts, or advanced scatter plots, Excelize has you covered. This project aims to add stock chart support for Excelize, include 4 kinds of box and whisker stock charts: "High-Low-Close", "Open-High-Low-Close", "Volume-High-Low-Clos", "Volume-Open-High-Low-Close".

![stock-chart](https://github.com/user-attachments/assets/e1f94bd3-c1b1-4052-9f5f-1c2c2d1af822)

#### Useful links

* Excelize documentation: https://xuri.me/excelize/en/chart.html
* godoc of Excelize's [AddChart](https://pkg.go.dev/github.com/xuri/excelize/v2#File.AddChart) and [AddChartSheet](https://pkg.go.dev/github.com/xuri/excelize/v2#File.AddChartSheet) function
* [Standard ECMA-376 Office Open XML File Formats](https://www.ecma-international.org/publications-and-standards/standards/ecma-376/)
* [Structure of a SpreadsheetML document (Open XML SDK)](https://learn.microsoft.com/en-us/office/open-xml/spreadsheet/structure-of-a-spreadsheetml-document)
* [Open XML SDK 2.5 for Microsoft Office (only works on the Windows)](https://github.com/OfficeDev/Open-XML-SDK/releases/tag/v2.5)
* [Standards Support](https://learn.microsoft.com/en-us/openspecs/standards_support/ms-stdsuplp/17a32be7-10b3-4025-bea4-133a66b4c689)
* [Google Chrome Extensions: OOXML Tools](https://chrome.google.com/webstore/detail/ooxml-tools/bjmmjfdegplhkefakjkccocjanekbapn)

#### Some aspects

* Implement the DML (Drawing Markup Language) model operating in the source code `drawing.go`
* Add unit test in the `chart_test.go` source code

#### Expected outcome

* Made Excelize's `AddChart` and `AddChartSheet` function support to create 4 kinds of stock chart
* Create a pull request on the GitHub with high quality code, the unit tests coverage should be 100%

#### Skills required

* Proficiency in Go programming
* A keen interest and curiosity in document processing and Office document format technologies

#### Possible mentors

@xuri

#### Project size

175h (medium)