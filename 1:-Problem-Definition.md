## Simulated-Annealing Cell-Based Routing Tool ##
## Ameer Abdelhadi ; ameer.abdelhadi@gmail.com ##
## The  University  of  British Columbia  2011 ##

This is an implemention of a simulated-annealing standard-cell placement tool.
The tool assigns physical locations to each cell in a circuit.

#### Target floorplan: ####
The cells are to be laid out in ny rows, each with nx cell sites:

```
  <----------- nx sites ----------->
^  .----. .----. .----.       .----.
|  |Cell| |Cell| |Cell| . . . |Cell|
|  |Site| |Site| |Site|       |Site|
|  '----' '----' '----'       '----'
n           Routing Channel
y  .----. .----. .----.       .----.
|  |Cell| |Cell| |Cell| . . . |Cell|
r  |Site| |Site| |Site|       |Site|
o  '----' '----' '----'       '----'
w           Routing Channel
s                  .
|                  .
|                  .
|  .----. .----. .----.       .----.
|  |Cell| |Cell| |Cell| . . . |Cell|
|  |Site| |Site| |Site|       |Site|
v  '----' '----' '----'       '----'
```

#### Objectives: ####
The optimization goal is to minimize the half-perimeter of the smallest bounding box containing all pins for each net, summed over all nets.

#### Assumptions: ####
1. Each cell is square and is the same size.
2. No site is assigned more than one cell.
3. The routing channel is the same height as one row of cells.
4. The distance between two cells is measured from the center of one cell to the center of the other.
5. There is no extra, artificial, penalty for a net which crosses a row.
6. The product nx*ny should be at least as large as the number of cells in the circuit.

#### circuit input format: ####
The first line contains 4 values:
1. the number of cells to be placed.
2. the number of connections between the cells.
3. the number of rows ny upon which the circuit should be placed.
4. the number of columns nx upon which the circuit should be placed.
In the following example, there are 3 cells, 3 connections between the cells, and the circuit should be placed on a chip with two rows of two cells each.

The netlist file then contains one line per net.
Each net can connect to two or more logic blocks.
For each line, the first number is the number of logic blocks to which this net connects.
The remaining numbers are the block numbers connected to this net.
Note that blocks are numbered from 0.
So, in the following example, there are three nets:
1. one that connects blocks 0, 1 and 2,
2. one that connects block 2 to block 0,
3. one that connects block 1 to block 2.

**example netlist:**
```
3 3 2 2
3 0 1 2
2 2 0
2 1 2
```

**corresponding circuit:**
```
				.---.
            .-->| 1 |--.
            |   '---'  |
    .---.   |          |
.-->| 0 |---|          |
|   '---'   |          |
|           |          '-->.---.
|           |              | 2 |--.
|           '------------->'---'  |
|                                 |
'---------------------------------'
```

**target chip:**
```
 _________________
|                 |
|  .----. .----.  |
|  |Cell| |Cell|  |
|  |Site| |Site|  |
|  '----' '----'  |
|  .----. .----.  |
|  |Cell| |Cell|  |
|  |Site| |Site|  |
|  '----' '----'  |
|_________________|
```