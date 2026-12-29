# tetramorium-xlsx

Reads and writes `.xlsx` spreadsheets, as Excel, LibreOffice and Google Sheets use them, for
[Tetramorium](https://github.com/bllyanos/tetramorium-lang). A row can be a struct.

**Status: experimental**, like Tetramorium itself. The API can change with every version. It needs Tetramorium 0.7.

## Installation

```sh
terium add github.com/bllyanos/tetramorium-xlsx
```

## Structs as rows

```terium
import files
import xlsx

struct Order do
  item: String
  @xlsx.Name("Unit price")
  @xlsx.Format("#,##0.00")
  price: Decimal
  @xlsx.Time
  ordered: Int
  note: Option[String]
end

fn export(orders: List[Order]) Result[Void, String] do
  file = xlsx.write([xlsx.sheet("Orders", Order, orders)])?
  files.write_bytes("orders.xlsx", file)
end

fn load(path: String) Result[List[Order], String], do: xlsx.read(files.read_bytes(path)?, Order)
```

The first row has the names of the columns. When reading, they can be in any order, and columns without a field are ignored. An error says
where a value does not fit: `row 3, price: expected a number, got "x"`.

| Annotation | |
| --- | --- |
| `@xlsx.Name("Unit price")` | the title of the column |
| `@xlsx.Time` | the `Int` is a date, in milliseconds since 1970 |
| `@xlsx.Format("0.0%")` | how the column looks, in the language of spreadsheets |

`read` takes the first sheet, or the one named in a third argument.

## Cells

```terium
import xlsx

fn report() Result[Bytes, String] do
  xlsx.write([
    xlsx.Sheet(
      name: "Report",
      has_header: true,
      rows: [
        [xlsx.Text("Tea"), xlsx.Text("Cups")],
        [xlsx.Text("Green"), xlsx.Number(3.0)],
        [xlsx.Text("All"), xlsx.Formula("SUM(B2:B2)")],
      ],
    ),
  ])
end
```

`xlsx.parse(file)` returns all sheets with their cells, and `xlsx.decode(rows, Order)` makes structs of some of the rows, for example
if there is a title above the names of the columns.

## Good to know

- **Texts stay texts.** One that begins with `=` is no formula, as it would be in a CSV file.
- **Dates have no time zone** in a spreadsheet, and are UTC here. To show the time of a place, add `time.offset(moment, zone)` before writing.
- **Numbers have 15 digits.** An `Int` with more is written as a text, as a long id would become another one.
- **Formulas** are calculated when a spreadsheet opens the file. Reading gives the last result, and not the formula.
- **Files of strangers** are fine: broken ones are an `Err`, and no more than 100 MB are unpacked. `xlsx.parse(file, most)` sets another limit.
- **Everything is in memory.** 100,000 rows with 8 columns need about 400 MB, and take one second to write and three to read.
- **Not included**: colors, borders, merged cells, pictures and charts, changing an existing file, and old `.xls` files.

## Development

```sh
terium test
```

The files were also checked with LibreOffice and openpyxl, but not with Excel itself yet.

## License

MIT or Apache-2.0, as you like.
