# TODO

### keep  
-controller  
-cell factory  

### fix  
-rules (uncertain how well implemented they are)  
-elements (probably not number tiles)  


***

### case rule  
number for cell  
cell for number ```change name (Originally "Possible cells for number")```

### contradiction  
Repeated number ```Split into *repeated column, repeated row*, and repeated cell```  
no number for cell  
+no cell for number ```cannot place number because being squeezed by numbers outside the cell```

### basic  
Last number for cell  
Last cell for number  
***

## 2/6 Update:

Test Board: Basic Rules.14538464


### EXAMPLE BOARD

<img width="192" alt="image" src="https://github.com/kchiu1/LEGUP-KYLE/assets/152306707/dc644e28-6c2a-41b6-89bc-e81c62590c73">

### SOLUTION

<img width="192" alt="image" src="https://github.com/kchiu1/LEGUP-KYLE/assets/152306707/b67fc37e-63c7-4957-a136-66eb3533c01f">

Issues with existing code:
 
- possible numbers for cell/cell for number swapped (both wrong anyway)

- advanced deduction is a dev tool

- new contradiction, fix case rules, fix other rules

- fix names

## 2/23 Update:

NEW:
add possible number for row, column, cell

continue testing