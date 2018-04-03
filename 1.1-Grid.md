# Grid

The materialize grid is made from rows and a combination of spaced and sized columns.  More information on the grid can be found at [http://materializecss.com/grid.html](http://materializecss.com/grid.html).  The Grid supports all the basic spacing classes.

## Unsupported

Currently the offset rules are not supported.

# Grid Example

```
[mdw-row
  container=[true|false]
  classes="list of extra-classes"
]
  [mdw-col
    sizes="s12 m6 l6"]Column 1[/mdw-col]
  [mdw-col
    sizes="s12 m6 l6"]Column 2[/mdw-col]    
[/mdw-row]
```