# Formatting

```ruby
book = Spreadsheet::Workbook.new
sheet = book.create_worksheet name: "Sheet 1"
row = sheet.row(1)
```

## To Change Row Color
```ruby
row.default_format = Spreadsheet::Format.new color: :red
```

## To Change Row Font
```ruby
row.default_format = Spreadsheet::Format.new font: Spreadsheet::Font.new("Courier New")
```

## To Combine Multiple Formats 
```ruby
row.default_format = Spreadsheet::Format.new color: :red, font: Spreadsheet::Font.new("Courier New")
```
