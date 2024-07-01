# Notices from Pebble actions

*In all cases, *Abort* is not visible to wait-change*.

*In **some** cases, *Hold* is not visible to wait-change, and it's not yet clear why.*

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
    Hold-->Doing;
    Doing-- fail threshold is passed -->Abort;
    Abort-->Error;
    Error-- new change -->Hold2;
    Hold2[Hold]-->Doing2;
    Doing2[Doing]-- check passes --> Done2;
    Done2[Done]-- new change -->Hold3;
    Hold3[Hold]-->Doing3;
    Doing3[Doing]-- fail threshold is passed -->Abort3;
    Abort3[Abort]-->Error3;
    Error3[Error]-- new change -->Hold4;
    Hold4[Hold]-->Doing4[Doing];
    Doing4-- check passes --> Done4;
    Done4[Done]-- new change -->Hold5[...];
```
