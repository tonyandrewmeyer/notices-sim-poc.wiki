# Notices from Pebble actions

*In all cases, *Abort* is not visible to wait-change*.

*In **some** cases, *Hold* is not visible to wait-change, and it's not yet clear why.*

TODO: aborting checks via removing them from the plan.

## start, stop, restart, replan

```mermaid
flowchart LR;
    Hold-->Doing;
    Doing--  success -->Done;
    Doing--  failure -->Abort;
    Abort-->Error;
```

## exec

```mermaid
flowchart LR;
    Hold-->Doing;
    Doing-->Done;
```

## checks

```mermaid
flowchart TD;
    subgraph perform-check-1
    Hold-->Doing;
    Doing-- fail threshold is passed -->Abort;
    Abort-->Error;
    end
    subgraph recover-check-1
    Hold2[Hold]-->Doing2;
    Doing2[Doing]-- check passes --> Done2;
    end
    subgraph perform-check-2
    Hold3[Hold]-->Doing3;
    Doing3[Doing]-- fail threshold is passed -->Abort3;
    Abort3[Abort]-->Error3;
    end
    Error-.->Hold2;
    Done2[Done]-.->Hold3;
    Error3[Error]-.->Hold5[...];
```
