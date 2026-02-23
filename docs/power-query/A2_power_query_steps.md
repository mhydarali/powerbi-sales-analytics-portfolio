# Power Query Transformations for A2.pbix

- Extracted: 2026-02-22 19:13:55
- Source file: `A2.pbix`
- Total queries/functions: 11

## Query Index

- [Category](#category)
- [Category hierarchy](#category-hierarchy)
- [Cities](#cities)
- [Corporation](#corporation)
- [Countries](#countries)
- [Customers](#customers)
- [FactSales](#factsales)
- [Flags](#flags)
- [Objectives](#objectives)
- [Products](#products)
- [SubCategory](#subcategory)

## Category

- Step count: 9
- Steps:
  1. `Source`
  2. `#"Filtered Rows"`
  3. `#"Removed Columns"`
  4. `#"Renamed Columns"`
  5. `#"Added Index"`
  6. `#"Renamed Columns1"`
  7. `#"Added Custom"`
  8. `#"Changed Type"`
  9. `#"Added Other Row"`

```powerquery
let
    Source = #"Category hierarchy",
    #"Filtered Rows" = Table.SelectRows(Source, each ([Parent] = "Corporation")),
    #"Removed Columns" = Table.RemoveColumns(#"Filtered Rows",{"Parent"}),
    #"Renamed Columns" = Table.RenameColumns(#"Removed Columns",{{"Children", "Category"}}),
    #"Added Index" = Table.AddIndexColumn(#"Renamed Columns", "Index", 1, 1, Int64.Type),
    #"Renamed Columns1" = Table.RenameColumns(#"Added Index",{{"Index", "CategoryID"}}),
    #"Added Custom" = Table.AddColumn(#"Renamed Columns1", "Corporation", each "Corporation"),
    #"Changed Type" = Table.TransformColumnTypes(#"Added Custom",{{"Corporation", type text}}),
    #"Added Other Row" = Table.InsertRows(
        #"Changed Type",
        Table.RowCount(#"Changed Type"),
        {[Category = "Other", CategoryID = -1, Corporation = "Corporation"]}
    )

in
    #"Added Other Row"
```

## Category hierarchy

- Step count: 9
- Steps:
  1. `Source`
  2. `#"Navigation 1"`
  3. `#"Changed column type"`
  4. `#"Promoted headers"`
  5. `#"Trimmed"`
  6. `#"Clean Parent"`
  7. `#"Blanks to Other"`
  8. `#"Filtered Non-Blank"`
  9. `#"Removed Duplicates"`

```powerquery
let
  Source = Excel.Workbook(
      Web.Contents("https://mcgill-my.sharepoint.com/personal/muhammad_hydarali_mail_mcgill_ca/Documents/Apps/Microsoft Power Query/Uploaded Files/DimensionsV2.xlsx"),
      null,
      true
  ),
  #"Navigation 1" = Source{[Item = "Category hierarchy", Kind = "Sheet"]}[Data],
  #"Changed column type" = Table.TransformColumnTypes(#"Navigation 1", {{"Column1", type text}, {"Column2", type text}}),
  #"Promoted headers" = Table.PromoteHeaders(#"Changed column type", [PromoteAllScalars = true]),

  // Trim
  #"Trimmed" = Table.TransformColumns(
      #"Promoted headers",
      {{"Parent", each if _ = null then null else Text.Trim(_), type text},
       {"Children", each if _ = null then null else Text.Trim(_), type text}}
  ),

  // Fix common misspellings in Parent (Children is already good)
  // IMPORTANT: do NOT convert null/blank Parent to "Other" here (we preserve root blank->Corporation)
  #"Clean Parent" = Table.TransformColumns(
      #"Trimmed",
      {{"Parent",
        each
          let t = if _ = null then null else Text.Proper(_)
          in
            if t = null or t = "" then null
            else if List.Contains({"Accessories","Accessoris","Accessries","Accesories","Accessory","Accesory"}, t) then "Accessories"
            else if List.Contains({"Clothing","Clothng","Clothin","Cloting"}, t) then "Clothing"
            else if List.Contains({"Components","Compnents","Componets","Compents","Component"}, t) then "Components"
            else if List.Contains({"Bikes","Bike"}, t) then "Bikes"
            else t,
        type text}}
  ),

  // Turn blanks into Other EXCEPT the root row where Children = "Corporation"
  #"Blanks to Other" =
    Table.FromRecords(
      List.Transform(
        Table.ToRecords(#"Clean Parent"),
        each
          if [Children] = "Corporation" then
            _
          else
            [
              Parent   = if [Parent] = null or Text.Trim(Text.From([Parent])) = "" then "Other" else [Parent],
              Children = if [Children] = null or Text.Trim(Text.From([Children])) = "" then "Other" else [Children]
            ]
      )
    ),

  // Remove blank rows and duplicates
  // IMPORTANT: allow the root row (blank Parent) when Children="Corporation"
  #"Filtered Non-Blank" =
    Table.SelectRows(
      #"Blanks to Other",
      each
        ([Children] <> null and [Children] <> "")
        and (
          ([Parent] <> null and [Parent] <> "")
          or ([Children] = "Corporation")
        )
    ),

  #"Removed Duplicates" = Table.Distinct(#"Filtered Non-Blank")

in
  #"Removed Duplicates"
```

## Cities

- Step count: 10
- Steps:
  1. `Source`
  2. `#"Navigation 1"`
  3. `#"Changed column type"`
  4. `#"Promoted headers"`
  5. `#"Unpivoted Columns"`
  6. `#"Filtered Non-Blank"`
  7. `#"Split CityRaw"`
  8. `#"Trimmed Text"`
  9. `#"Changed Types 2"`
  10. `#"Renamed columns"`

```powerquery
let
  Source = Excel.Workbook(Web.Contents("https://mcgill-my.sharepoint.com/personal/muhammad_hydarali_mail_mcgill_ca/Documents/Apps/Microsoft Power Query/Uploaded Files/DimensionsV2.xlsx"), null, true),
  #"Navigation 1" = Source{[Item = "Cities", Kind = "Sheet"]}[Data],
  #"Changed column type" = Table.TransformColumnTypes(#"Navigation 1", {{"Column1", type text}, {"Column2", type text}, {"Column3", type text}}),
  #"Promoted headers" = Table.PromoteHeaders(#"Changed column type", [PromoteAllScalars = true]),

  // Unpivot France/Germany/Canada into rows
  #"Unpivoted Columns" = Table.Unpivot(#"Promoted headers", {"France", "Germany", "Canada"}, "Country", "CityRaw"),

  // Remove blanks/nulls (because France/Canada have lots of empty cells)
  #"Filtered Non-Blank" = Table.SelectRows(#"Unpivoted Columns", each [CityRaw] <> null and Text.Trim([CityRaw]) <> ""),

  // Split "658-narbonne" into cityID and City
  #"Split CityRaw" = Table.SplitColumn(#"Filtered Non-Blank", "CityRaw", Splitter.SplitTextByDelimiter("-", QuoteStyle.Csv), {"cityID", "City"}),

  // Clean spaces
  #"Trimmed Text" = Table.TransformColumns(#"Split CityRaw", {{"Country", Text.Trim, type text}, {"City", Text.Trim, type text}}),

  // Set types
  #"Changed Types 2" = Table.TransformColumnTypes(#"Trimmed Text", {{"cityID", Int64.Type}, {"City", type text}, {"Country", type text}}),
  #"Renamed columns" = Table.RenameColumns(#"Changed Types 2", {{"cityID", "CityID"}})
in
  #"Renamed columns"
```

## Corporation

- Step count: 3
- Steps:
  1. `Source`
  2. `#"Removed Other Columns"`
  3. `#"Removed Duplicates"`

```powerquery
let
    Source = Category,
    #"Removed Other Columns" = Table.SelectColumns(Source,{"Corporation"}),
    #"Removed Duplicates" = Table.Distinct(#"Removed Other Columns")
in
    #"Removed Duplicates"
```

## Countries

- Step count: 8
- Steps:
  1. `Source`
  2. `#"Navigation 1"`
  3. `#"Promoted headers"`
  4. `#"Changed column type"`
  5. `#"Renamed columns"`
  6. `#"Merged Queries"`
  7. `#"Expanded Flags"`
  8. `#"Renamed Columns"`

```powerquery
let
  Source = Excel.Workbook(Web.Contents("https://mcgill-my.sharepoint.com/personal/muhammad_hydarali_mail_mcgill_ca/Documents/Apps/Microsoft Power Query/Uploaded Files/DimensionsV2.xlsx"), null, true),
  #"Navigation 1" = Source{[Item = "Countries", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"CountryID", Int64.Type}, {"Name", type text}}),
  #"Renamed columns" = Table.RenameColumns(#"Changed column type", {{"Name", "Country"}}),
    #"Merged Queries" = Table.NestedJoin(#"Renamed columns", {"Country"}, Flags, {"Country"}, "Flags", JoinKind.LeftOuter),
    #"Expanded Flags" = Table.ExpandTableColumn(#"Merged Queries", "Flags", {"FlagBase64"}, {"FlagBase64"}),
    #"Renamed Columns" = Table.RenameColumns(#"Expanded Flags",{{"FlagBase64", "Flag"}})
in
    #"Renamed Columns"
```

## Customers

- Step count: 8
- Steps:
  1. `Source`
  2. `#"Promoted headers"`
  3. `#"Changed column type"`
  4. `#"Parsed BirthDate"`
  5. `#"Parsed DateFirstPurchase"`
  6. `#"Renamed columns"`
  7. `#"Kept Columns"`
  8. `#"Added Custom"`

```powerquery
let
  Source = Csv.Document(
      Web.Contents("https://mcgill-my.sharepoint.com/personal/muhammad_hydarali_mail_mcgill_ca/Documents/Apps/Microsoft Power Query/Uploaded Files/Customers.csv"),
      [Delimiter = ",", Columns = 29, Encoding = 65001, QuoteStyle = QuoteStyle.None]
  ),
  #"Promoted headers" = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),

  #"Changed column type" = Table.TransformColumnTypes(
      #"Promoted headers",
      {{"CustomerKey", Int64.Type}, {"GeographyKey", Int64.Type}, {"FirstName", type text}, {"LastName", type text}, {"BirthDate", type text}, {"MaritalStatus", type text}, {"Gender", type text}, {"YearlyIncome", Int64.Type}, {"TotalChildren", Int64.Type}, {"NumberChildrenAtHome", Int64.Type}, {"EnglishEducation", type text}, {"EnglishOccupation", type text}, {"NumberCarsOwned", Int64.Type}, {"DateFirstPurchase", type text}}
  ),

  // Parse BirthDate
  #"Parsed BirthDate" = Table.TransformColumns(
      #"Changed column type",
      {{"BirthDate", each try Date.FromText(_, "en-GB") otherwise null, type date}}
  ),

  // Parse DateFirstPurchase
  #"Parsed DateFirstPurchase" = Table.TransformColumns(
      #"Parsed BirthDate",
      {{"DateFirstPurchase", each try Date.FromText(_, "en-GB") otherwise null, type date}}
  ),

  // Rename key
  #"Renamed columns" = Table.RenameColumns(
      #"Parsed DateFirstPurchase",
      {{"CustomerKey", "CustomerID"}}
  ),

  // Keep only clean English columns
  #"Kept Columns" = Table.SelectColumns(
      #"Renamed columns",
      {
        "CustomerID",
        "GeographyKey",
        "FirstName",
        "LastName",
        "BirthDate",
        "Gender",
        "MaritalStatus",
        "YearlyIncome",
        "TotalChildren",
        "NumberChildrenAtHome",
        "EnglishEducation",
        "EnglishOccupation",
        "NumberCarsOwned",
        "DateFirstPurchase"
      }
  ),
    #"Added Custom" = Table.AddColumn(#"Kept Columns", "BirthDate_Clean", each if Date.Year([BirthDate]) > 2000 
then Date.AddYears([BirthDate], -100) 
else [BirthDate])
in
    #"Added Custom"
```

## FactSales

- Step count: 1
- Steps:
  1. `Source`

```powerquery
let
    Source = Table.Combine({#"Canada-2020", #"Canada-2021", #"Canada-2022", #"Canada-2023", #"Canada-2024", #"Canada-2025", #"Exercice2-Germany", #"Exercice2-France"})
in
    Source
```

## Flags

- Step count: 5
- Steps:
  1. `Source`
  2. `#"Added Custom"`
  3. `#"Removed Columns"`
  4. `#"Replaced Value"`
  5. `#"Renamed Columns"`

```powerquery
let
    Source = Folder.Files("C:\Users\mhydarali\Desktop\Data\Images\Flags"),
    #"Added Custom" = Table.AddColumn(Source, "FlagBase64", each TranslateBinary([Content])),
    #"Removed Columns" = Table.RemoveColumns(#"Added Custom",{"Content", "Extension", "Date accessed", "Date modified", "Date created", "Attributes", "Folder Path"}),
    #"Replaced Value" = Table.ReplaceValue(#"Removed Columns",".png","",Replacer.ReplaceText,{"Name"}),
    #"Renamed Columns" = Table.RenameColumns(#"Replaced Value",{{"Name", "Country"}})
in
    #"Renamed Columns"
```

## Objectives

- Step count: 4
- Steps:
  1. `Source`
  2. `#"Navigation 1"`
  3. `#"Promoted headers"`
  4. `#"Changed column type"`

```powerquery
let
  Source = Excel.Workbook(Web.Contents("https://mcgill-my.sharepoint.com/personal/muhammad_hydarali_mail_mcgill_ca/Documents/Apps/Microsoft Power Query/Uploaded Files/ObjectivesV2.xlsx"), null, true),
  #"Navigation 1" = Source{[Item = "Sheet1", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"Country", type text}, {"Year", Int64.Type}, {"Quarter", type text}, {"YearQuarter", type text}, {"Min", Int64.Type}, {"Target", Int64.Type}, {"Max", Int64.Type}})
in
  #"Changed column type"
```

## Products

- Step count: 9
- Steps:
  1. `Source`
  2. `#"Navigation 1"`
  3. `#"Promoted headers"`
  4. `#"Kept Columns"`
  5. `#"Changed Types"`
  6. `#"StartDate to Date"`
  7. `#"EndDate to Date"`
  8. `#"Renamed columns"`
  9. `#"Replaced Value"`

```powerquery
let
  Source = Excel.Workbook(
      Web.Contents("https://mcgill-my.sharepoint.com/personal/muhammad_hydarali_mail_mcgill_ca/Documents/Apps/Microsoft Power Query/Uploaded Files/DimensionsV2.xlsx"),
      null,
      true
  ),
  #"Navigation 1" = Source{[Item = "Products", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),

  // Keep only necessary columns
  #"Kept Columns" = Table.SelectColumns(
      #"Promoted headers",
      {
        "ProductKey",
        "ProductSubcategoryKey",
        "EnglishProductName",
        "Color",
        "StandardCost",
        "ListPrice",
        "ProductLine",
        "Class",
        "Style",
        "ModelName",
        "StartDate",
        "EndDate",
        "Status"
      }
  ),

  // Set base types: keep dates as TEXT first so we can parse safely
  #"Changed Types" = Table.TransformColumnTypes(
      #"Kept Columns",
      {
        {"ProductKey", Int64.Type},
        {"ProductSubcategoryKey", Int64.Type},
        {"EnglishProductName", type text},
        {"Color", type text},
        {"StandardCost", type number},
        {"ListPrice", type number},
        {"ProductLine", type text},
        {"Class", type text},
        {"Style", type text},
        {"ModelName", type text},
        {"StartDate", type any},
        {"EndDate", type any},
        {"Status", type text}
      }
  ),

  // StartDate: often Excel serial -> convert if it's a number, otherwise try parse text
  #"StartDate to Date" = Table.TransformColumns(
      #"Changed Types",
      {{"StartDate",
        each
          if _ = null then null
          else
            if Value.Is(_, type number) then Date.From(#date(1899, 12, 30) + #duration(_, 0, 0, 0))
            else
              let t = Text.Trim(Text.From(_))
              in (try Date.FromText(t, "en-US") otherwise try Date.FromText(t, "en-GB") otherwise null),
        type date}}
  ),

  // EndDate: handle blanks, datetime text like "2007-12-28 00:00:00", or Excel serial numbers
  #"EndDate to Date" = Table.TransformColumns(
      #"StartDate to Date",
      {{"EndDate",
        each
          if _ = null then null
          else
            if Value.Is(_, type number) then Date.From(#date(1899, 12, 30) + #duration(_, 0, 0, 0))
            else
              let t = Text.Trim(Text.From(_))
              in
                if t = "" then null
                else
                  // try datetime first (your screenshot), then plain date
                  (try Date.From(DateTime.FromText(t, "en-US")) otherwise
                   try Date.From(DateTime.FromText(t, "en-GB")) otherwise
                   try Date.FromText(t, "en-US") otherwise
                   try Date.FromText(t, "en-GB") otherwise null),
        type date}}
  ),
  #"Renamed columns" = Table.RenameColumns(#"EndDate to Date", {{"ProductKey", "ProductID"}, {"ProductSubcategoryKey", "SubcategoryID"}}),
    #"Replaced Value" = Table.ReplaceValue(#"Renamed columns",null,-1,Replacer.ReplaceValue,{"SubcategoryID"})

in
  #"Replaced Value"
```

## SubCategory

- Step count: 10
- Steps:
  1. `Source`
  2. `#"Navigation 1"`
  3. `#"Promoted headers"`
  4. `#"Changed column type"`
  5. `#"Renamed columns"`
  6. `#"Merged Queries"`
  7. `#"Expanded Category hierarchy"`
  8. `#"Renamed Columns"`
  9. `#"Added Other Row"`
  10. `#"Removed Columns"`

```powerquery
let
  Source = Excel.Workbook(Web.Contents("https://mcgill-my.sharepoint.com/personal/muhammad_hydarali_mail_mcgill_ca/Documents/Apps/Microsoft Power Query/Uploaded Files/DimensionsV2.xlsx"), null, true),
  #"Navigation 1" = Source{[Item = "SubCategory", Kind = "Sheet"]}[Data],
  #"Promoted headers" = Table.PromoteHeaders(#"Navigation 1", [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {{"SubcategoryKey", Int64.Type}, {"SubcategoryName", type text}, {"Description", type text}}),
  #"Renamed columns" = Table.RenameColumns(#"Changed column type", {{"SubcategoryKey", "SubcategoryID"}}),
    #"Merged Queries" = Table.NestedJoin(#"Renamed columns", {"SubcategoryName"}, #"Category hierarchy", {"Children"}, "Category hierarchy", JoinKind.LeftOuter),
    #"Expanded Category hierarchy" = Table.ExpandTableColumn(#"Merged Queries", "Category hierarchy", {"Parent", "Children"}, {"Parent", "Children"}),
    #"Renamed Columns" = Table.RenameColumns(#"Expanded Category hierarchy",{{"Parent", "Category"}}),
  #"Added Other Row" =
      Table.InsertRows(
          #"Expanded Category hierarchy",
          0,
          {
              [
                  SubcategoryID = -1,
                  SubcategoryName = "Other",
                  Description = "Unassigned products",
                  Parent = "Other",
                  Children = null
              ]
          }
      ),
    #"Removed Columns" = Table.RemoveColumns(#"Added Other Row",{"Children"})
in
    #"Removed Columns"
```