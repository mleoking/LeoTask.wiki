Tasks can be started either from a program or the command line. Below is an example to run the tasks from a program:

```java
 public static void main(String[] args) {
  Tasks tasks = new Tasks();
  tasks.sFLoad = "rolldice.xml";
  tasks.start();
  System.exit(0);
 }
```

To run the same tasks from the command line:

```Bash
 java -jar leotask.jar -load=rolldice.xml
```

The task class (e.g. org.leores.task.app.RollDice) should be either sealed in the leotask.jar or within the class path of Java. Below is the screen output of the example:

```
LeoTask 1.0.0 (C) Changwang Zhang ...
name=rolldice nRepeats=2000 seed=1429455691359 ...
cores=4 nThreads=3
Roll Dice 1.0 (C) Changwang Zhang mleoking@gmail.com
Start Task: 1/12 Elapsed Time: 0.078 Seconds.
Start Task: 2/12 Elapsed Time: 0.078 Seconds.
Start Task: 3/12 Elapsed Time: 0.078 Seconds.
Checkpoint saved to: rolldice_0419@1601_check.4.ckp
Start Task: 4/12 Elapsed Time: 0.843 Seconds.
Start Task: 5/12 Elapsed Time: 0.843 Seconds.
Start Task: 6/12 Elapsed Time: 0.875 Seconds.
Start Task: 7/12 Elapsed Time: 1.515 Seconds.
Checkpoint saved to: rolldice_0419@1601_check.8.ckp
Start Task: 8/12 Elapsed Time: 1.859 Seconds.
Start Task: 9/12 Elapsed Time: 1.859 Seconds.
Start Task: 10/12 Elapsed Time: 2.546 Seconds.
Start Task: 11/12 Elapsed Time: 2.562 Seconds.
Checkpoint saved to: rolldice_0419@1601_check.12.ckp
Start Task: 12/12 Elapsed Time: 3.406 Seconds.
Log statistic data Elapsed Time: 0.06796666666666666 Minutes.
Finished 12/12 Tasks in 0.12968333333333334 Minutes.
```