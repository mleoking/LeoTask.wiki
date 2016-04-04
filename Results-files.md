#Comma Separated Values (CSV) files

The analysed results are by default saved into a plain text based Comma Separated Values (CSV) file. The file presents results in both detailed format and compact format. The detailed format (**Table 1** and **Table 2**) includes all values, and their Max, Min, Average, and Standard Deviation (uncorrected); while the compact format (**Table 3**) only shows the average values. 

**Table 1**. Detailed statistics for _sum_ conditioned on (_nSide_, _nDice_) pair. 
The results are collected after each repeat of a task. There are 2000 values of _sum_ for each pair of (_nSide_, _nDice_); they correspond to the value of _sum_ in each repeat of a task. 

nSide | nDice | Max | Min | Std | Avg | N | Vals
----- | ----- | --- | --- | --- | --- | --- | ----
2 | 2 | 4 | 2 | 0.708462 | 3.009 | 2000 | [3,3,...,4]
2 | 3 | 6 | 3 | 0.873496 | 4.502 | 2000 | [5,5,...,3]
2 | 4 | 8 | 4 | 0.993969 | 6.005 | 2000 | [6,7,...,6]
2 | 5 | 10 | 5 | 1.137478 | 7.488 | 2000 | [8,7,...,9]
4 | 2 | 8 | 2 | 1.577594 | 5.014 | 2000 | [5,6,...,7]
4 | 3 | 12 | 3 | 1.948332 | 7.5015 | 2000 | [9,9,...,4]
4 | 4 | 16 | 4 | 2.21322 | 10.0125 | 2000 | [11,10,...,12]
4 | 5 | 20 | 5 | 2.542465 | 12.4705 | 2000 | [14,12,...,14]
6 | 2 | 12 | 2 | 2.41907 | 7.01 | 2000 | [6,9,...,10]
6 | 3 | 18 | 3 | 2.996655 | 10.4925 | 2000 | [12,13,...,5]
6 | 4 | 23 | 4 | 3.400648 | 14.0095 | 2000 | [15,14,...,17]
6 | 5 | 29 | 5 | 3.909699 | 17.4525 | 2000 | [19,17,...,20]

**Table 2**. Detailed statistics for _sum_ conditioned on _nDice_. The results are collected after each repeat of a task. The _sum_ of tasks with a same _nDice_ value but different _nSide_ values are aggregated. There are 3 different _nSide_ values (2,4,6) and each task is repeated 2000 times. So that there are in total 6000=3x2000 values of _sum_ collected for each _nDice_ value.

nDice | Max | Min | Std | Avg | N | Vals
----- | --- | --- | --- | --- | --- | ----
2 | 12 | 2 | 2.369714 | 5.011 | 6000 | [6,9,...,10]
3 | 18 | 3 | 3.239444 | 7.498667 | 6000 | [9,9,...,4]
4 | 23 | 4 | 4.061476 | 10.009 | 6000 | [6,6,...,7]
5 | 29 | 5 | 4.922376 | 12.47033 | 6000 | [8,7,...,9]


**Table 3**. Statistic results in the compact format showing only the average.

nSide | nDice | sum | #$sum$/$nDice$#
----- | ----- | --- | ---------------
2 | 2 | 3.009 | 1.5045
2 | 3 | 4.502 | 1.500667
2 | 4 | 6.005 | 1.50125
2 | 5 | 7.488 | 1.4976
4 | 2 | 5.014 | 2.507
4 | 3 | 7.5015 | 2.5005
4 | 4 | 10.0125 | 2.503125
4 | 5 | 12.4705 | 2.4941
6 | 2 | 7.01 | 3.505
6 | 3 | 10.4925 | 3.4975
6 | 4 | 14.0095 | 3.502375
6 | 5 | 17.4525 | 3.4905