# Olympic Runner Selection System

The fastest runner by best time can be different from the fastest by average time. This Java coursework project maintains both rankings as athletes enter the race and individual run times are added or removed.

## A small example

Suppose A records times of 10 and 16, and B records 12 and 13. A has the best single time (10). B has the best average (12.5 versus 13). Removing A’s run of 16 changes the average ranking while leaving A’s best time intact.

The `Race` class updates indexes by runner ID, minimum time, and average time. It exposes separate queries for each ranking, so a caller can ask for the leader or a particular runner’s rank. [Race operations](Olympic%20Runner%20Selection%20System/src/Race.java) · [Best-time index](Olympic%20Runner%20Selection%20System/src/MinTree.java) · [Average-time index](Olympic%20Runner%20Selection%20System/src/AvgTree.java)

## Run the bundled example

With a JDK installed, run these commands from the repository root:

```bash
cd 'Olympic Runner Selection System/src'
javac *.java
java Main
```

The bundled example registers two runners and records one time of 118.0. [Example source](Olympic%20Runner%20Selection%20System/src/Main.java)
