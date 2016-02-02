```
  annealing INFILE [OPTIONS]
```

**Options:**
```
  -help       (also -h): Print this message
  -gui        (also -g): Enable graphical user interface (GUI) 
                         Automatically enable if postscript is enabled
  -verbose    (also -v): Enable verbose logging,
                         Automatically enable if GUI is disabled
  -postscript (also -p): Generate PostScript every screen refresh
                         Gill enable GUI mode
  -refresh    (also -r): Refresh rate, followed by an integer indicating
                         the number of temperature changes loops between
                         screen refresh;  wait for 'proceed' to continue
                         Default is 10
  -inittemp   (also -i): Initial temperature, followed by a double float
                         Default is 200, multiplied by initialCost
                         (same as VPR from utoronto)
  -freezetemp (also -f): Freezing temperature, followed by a double float
                         Default is 5e-6, multiplied by initialCost/net#
                         (same as VPR from utoronto)
  -coolrate   (also -c): Cooling rate, followed by a double float
                         Default is 0.95 (same as VPR from utoronto)
  -movetemp   (also -m): Moves per temperature change, followed by an interger
                         Default is 100, multiplied by (cells#)^(4/3)
                         (same as VPR from utoronto)
```
					 
**Infile syntax:**
```
  <CELLS#> <NET#> <ROWS#> <COLUMNS#>
  <#CELLS_CONNECTED_TO_NET_1> <LIST_OF_CELLS_CONNECTED_TO_NET_1>
  <#CELLS_CONNECTED_TO_NET_2> <LIST_OF_CELLS_CONNECTED_TO_NET_2>
  ...
  <#CELLS_CONNECTED_TO_NET_n> <LIST_OF_CELLS_CONNECTED_TO_NET_n>
```

**Examples:**
```
  annealing cps.txt (using default options)
  annealing cps.txt -gui -movetemp 1 (GUI enables, refresh every temperature)
  annealing cps.txt -gui -verbose -postscript -inittemp 300        \
                    -freezetemp 0.000001 -coolrate 0.97 -movetemp 100
  annealing cps.txt -g -v -p -i 200 -f 0.000001 -c 0.97 -m 100 (same as above)
```