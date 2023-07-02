Remove duplicate rows.

When you want to treat hierarchical data into a single table, you end with many duplicates; as you can see in 
[country exemple](https://github.com/sebkeim/insrcdata/blob/main/examples/country/insrcdata/countries.csv):

|  country |  subregion |  region |
|:-:|---|---|
|  Estonia | Northern Europe  | Europe  |
|  Finland |   Northern Europe  |  Europe |
|  France | Western Europe  | Europe  |

In source code, we will avoid this duplicate by creating several tables related by [column join](https://github.com/sebkeim/insrcdata/wiki/Column-join). To use the same source data, we will have to ignore duplicated rows during generation of the table storing upper level objects of the hierarchy. 

## configuration file

In the *col* subsection, add the *single* field with the *true* value.
```toml
[[table]]

[[table.col]]
single = true
```

If several rows have the same value for this column, only the first row is kept; rows with empty values are also skipped.

You can set this flag for several columns of the table: the row will be skipped if all the columns are equal.