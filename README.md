# Agent Report Converter

A single-page tool that turns the monthly INS order sheet (`.xlsx`) into an agent-wise report.

- Total orders = sum of the quantity column; `DELIVERED` = confirmed; any other status = cancelled.
- Confirm and Cancelled numbers can be edited, and the report printed or downloaded as Excel.
- Files are read in the browser and never uploaded. Reports are saved in the browser's localStorage.

`index.html` is self-contained and includes [ExcelJS](https://github.com/exceljs/exceljs) (MIT).
