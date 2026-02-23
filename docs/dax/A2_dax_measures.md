# DAX Measures and Model Summary

- Total measures: 47
- Total relationships: 16

## Representative Measures

### Total Sales
- Table: `Measure`
```DAX
SUM(FactSales[SalesAmount])
```

### Sales YTD
- Table: `Measure`
```DAX
TOTALYTD(
    [Total Sales],
    DimDate[Date]
)
```

### Sales Same Period LY
- Table: `Measure`
```DAX
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(DimDate[Date])
)
```

### Gain/Loss LY
- Table: `Measure`
```DAX
[Total Sales] - [Sales Same Period LY]
```

### % Gain/Loss LY
- Table: `Measure`
```DAX
DIVIDE ( [Gain/Loss LY], [Sales Same Period LY] )
```

### Target
- Table: `Measure`
```DAX
SUM ( Objectives[Target] )
```

### Sales vs Target $
- Table: `Measure`
```DAX
[Total Sales] - [Target]
```

### Sales vs Target %
- Table: `Measure`
```DAX
DIVIDE ( [Sales vs Target $], [Target] )
```

### Target (Ignore Product)
- Table: `Measure`
```DAX
CALCULATE(
    [Target],
    REMOVEFILTERS(Products),
    REMOVEFILTERS(SubCategory),
    REMOVEFILTERS(Category)
)
```

### Sales vs Target $ (Ignore Product)
- Table: `Measure`
```DAX
[Total Sales (Ignore Product)] - [Target (Ignore Product)]
```

### Sales vs Target % (Ignore Product)
- Table: `Measure`
```DAX
DIVIDE ( [Sales vs Target $ (Ignore Product)], [Target (Ignore Product)] )
```

### Quota Increase % Value
- Table: `Quota Increase %`
```DAX
SELECTEDVALUE('Quota Increase %'[Quota Increase %], 0.07)
```

### Monthly Target Value
- Table: `Monthly Target`
```DAX
SELECTEDVALUE('Monthly Target'[Monthly Target], 1500000)
```

### Simulated Sales 2026
- Table: `Measure`
```DAX
VAR inc = [Quota Increase % Value]
RETURN
[Sales 2025 Monthly] * ( 1 + inc )
```

### Gap to Target
- Table: `Measure`
```DAX
[Simulated Sales 2026] - [Monthly Target (Selected)]
```

### Total Customers
- Table: `Measure`
```DAX
DISTINCTCOUNT(Customers[CustomerID])
```

### Sales per Customer
- Table: `Measure`
```DAX
DIVIDE([Total Sales], [Total Customers])
```

## Full Exports

- `A2_dax_measures.csv`: complete list of extracted measures and expressions.
- `A2_relationships.csv`: extracted relationship metadata from the semantic model.