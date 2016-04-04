Every application should extend the Task class and implement the application by overriding Task's methods. **Fig. 1** shows the default method flow for a task. There are 6 default built-in time points for result collection: 1) _beforeTask_: before the start of a task, 2) _beforeRept_: before starting a repeated run of a task, 3) _beforeStep_: before starting a step in a run, 4) _afterStep_: after finishing a step in a run, 5) _afterRept_: after finishing a repeated run of a task, 6) _afterTask_: after finishing a task.

![Method Flow](figures/fig-method-flow3.png)

**Fig. 1**. Default method flow and time points for a task. 

Blow is an example application RollDice. The application simulates to roll a dice at each step. Each dice has _nSide_ sides, and there are _nDice_ dices. In total it conducts _nDice_ steps in each repeat of a task.

```java
public class RollDice extends Task {
  public Integer nSide; //Number of dice sides
  public Integer nDice; //Number of dices to roll
  public Integer sum;

  public boolean prepTask() {
    boolean rtn = nSide > 0 && nDice > 0;
    return rtn;
  }

  public void beforeRept() {
    super.beforeRept();
    sum = 0;
  }

  public boolean step() {
    boolean rtn = iStep <= nDice;
    if (rtn) {
      sum += (int) (rand.nextDouble() * nSide + 1);
    }
    return rtn;
  }
}
```

