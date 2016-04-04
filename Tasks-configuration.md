A configuration file is used to specify the tasks to be conducted. The configuration file is written in the Extensible Markup Language (XML). Below is an example configuration for RollDice:

```xml
<Tasks>
  <name val="rolldice"/><usage val="0.9"/><nRepeats val="2000"/><checkInterval val="4"/>
  <variables class="org.leores.task.app.RollDice">    
    <nSide val="2;4;6"/>
    <nDice val="2:1:5"/>
  </variables>
  <statistics>
    <members>
      <i><info val="Fig1%pltm+@afterRept@"/>
          <valVar val="sum;#$sum$/$nDice$#"/><parVars val="nSide;nDice"/></i>
      <i><info val="Fig2%plt+@afterRept@"/><valVar val="sum"/><parVars val="nSide"/></i>
      <i><info val="Fig3%plt+@afterRept@"/><valVar val="sum"/><parVars val="nDice"/></i> 
    </members>
  </statistics>
</Tasks>
```

The configuration has three sections. The first section includes the values for the parameters of the framework. The example configuration entitles (_name_) the tasks ``rolldice'', allocates (_usage_) 90% CPU cores to run the tasks, sets each task to repeat (_nRepeats_) 2000 times, and set checkpoint files (_checkInterval_) to be saved very 4 tasks.

The second section is the _variables_ block, setting up the parameters of the task. The values of each task parameter can be configured using the expressions in **Table 1**. In the example, the task is set to be _org.leores.task.app.RollDice_. The values of RollDice's two parameters are provided. _nSide_ has 3 values: 2, 4, and 6. _nDice_ has 4 values:2, 3, 4, and 5. There are 12=3x4 combinations of parameter values in this configuration. 12 tasks each with a different combination of parameter values will be conducted in parallel. Checkpoint files will be saved when the 4th, 8th, and 12th task starts.

**Table 1.** Value expressions.

Expression | Usage | Example
---------- | ----- | -------
Enumerated values | value1;value2;...  | 1;2;3;4 = [1, 2, 3, 4]
Repeated values | value@times  | 2@3 = [2, 2, 2]
Stepped values | from:step:to  | 1:0.5:3 = [1, 1.5, 2, 2.5, 3]
Nested expressions | Use repeated and stepped expressions within enumerated expressions | 0:1:3;5@2;4;8 = [0, 1, 2, 3, 5, 5, 4, 8]
Value blocks | block1}block2}... content in each block will NOT be expanded! | 0:1:3}5@2}4}8 = [0:1:3, 5@2, 4, 8]  

The third section is the _statistics_ block, describing how and when the task results are aggregated. Each _statistic_ (result) has three parameters: _info_, _valVar_, and _parVars_. Parameter _info_ includes the time point(s) relevant to the statistic. There are 6 default time points shown in **Fig. 1** to decide when the statistic is collected. There are 6 default built-in time points for result collection: 1) _beforeTask_: before the start of a task, 2) _beforeRept_: before starting a repeated run of a task, 3) _beforeStep_: before starting a step in a run, 4) _afterStep_: after finishing a step in a run, 5) _afterRept_: after finishing a repeated run of a task, 6) _afterTask_: after finishing a task.

![Method Flow](figures/fig-method-flow3.png)

**Fig. 1**. Default method flow and time points for a task. 

There are some optional special time points, shown in **Table 2**, to set additional output of the statistics. Each time point ends with ``@''.

**Table 2**. Special time points

Name | Description
---- | -----------
%plt+ | Output the statistic as Gnuplot figure script.
%pltm+ | Same as %plt+ but draw multiple variables in one figure when _valVar_ includes more than one variable.
%print+ | Print the statistic on the screen.
%printm+ | Same as %print but print multiple variables together when _valVar_ includes more than one variable.

All statistics will be saved in a Comma Separated Values (CSV) file by default. Parameter _valVar_ and _parVars_ together decide how the results are aggregated. For example, a statistic with _valVar=y_ and _parVars=x_ analyse _y_ conditioned on _x_. _valVar_ and _parVars_ can include 1) the variables of the task class (e.g. RollDice), and 2) evaluation expressions shown in **Table 3**.

**Table 3**. Evaluation expressions.

Expression | Usage
---------- | -----
Variable | $variable$
Function | $function(parameter list)$
Calculation | #mathematical expression#
Nested | Put variable and functions in calculation. For example: #$v1$+$f1(100)$#

In the example, there are 3 statistics. They respectively analyse: 1) _sum_ and _#$sum$/$nDice$#_ (average outcome of a roll of a dice) conditioned on (_nSide_, _nDice_) pair after each repeat of a task; 2) _sum_ conditioned on _nSide_ after each repeat of a task; and 3) _sum_ conditioned on _nDice_ after each repeat of a task.

# Appendix
The mathematical expression in **Table 3** supports 1) mathematical operators +,-,*,/,%,^; 2) boolean operators ==,!=,<>,<,<=,>,>=,&&,||; and 3) functions NOT(exp), RANDOM(), MIN(e1, e2), MAX(e1, e2), ABS(exp), ROUND(exp, precision), LOG(exp), SQRT(exp), SIN(exp), COS(exp), TAN(exp), SINH(exp), COSH(exp), TANH(exp), RAD(exp), DEG(exp). 