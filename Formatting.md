# Formatting

```ruby
book = Spreadsheet::Workbook.new
sheet = book.create_worksheet name: "Sheet 1"
row = sheet.row(1)
```

## To Change All Cells Color on a Sheet
```ruby
sheet.default_format = Spreadsheet::Format.new color: :blue
```

## To Change Row Color
```ruby
row.default_format = Spreadsheet::Format.new color: :red
```

## To Change Row Font
```ruby
row.default_format = Spreadsheet::Format.new font: Spreadsheet::Font.new("Courier New")
```

## To Change Font Size
```ruby
Spreadsheet::Font.new("Courier New", size: 14)
```

## To Combine Multiple Formats 
```ruby
row.default_format = Spreadsheet::Format.new font: Spreadsheet::Font.new("Courier New", color: :red)
```
