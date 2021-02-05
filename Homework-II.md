#HWK2 

## A* 
### CollectMineralShards
Description

A map with 2 Marines and an endless supply of Mineral Shards. Rewards are earned by moving the Marines to collect the Mineral Shards, with optimal collection requiring both Marine units to be split up and moved independently. Whenever all 20 Mineral Shards have been collected, a new set of 20 Mineral Shards are spawned at random locations (at least 2 units away from all Marines).

## Hill climbing

[Hill Climbing Algorithm --> Computerphile](https://www.youtube.com/watch?v=oSdPmxRCWws)

[MIT COURSEWARE](https://www.youtube.com/watch?v=j1H3jAAGlEA&t=1560s)

```{r, eval = TRUE}
Algo (Hill Climbing):
    bestEval = -INF
    currentNode = startNode
    bestNode = None
    for MAX times:
        if EVAL(currentNode) > bestEval:
            bestEval = EVAL(currentNode)
            bestNode = currentNode
        L = NEIGHBORS(currentNode)
        tempMaxEval = -INF
        for all x in L:
            if EVAL(x) > tempMaxEval:
                currentNode = x
                tempMaxEval = EVAL(x)
    return currentNode
```

## Simulated Annealing
[The simulated annealing algorithm explained with an analogy to a toy](https://www.youtube.com/watch?v=eBmU1ONJ-os)

Based on temodynamics models of cristalization

[Sudoku Code example](https://github.com/challengingLuck/youtube/blob/master/sudoku/sudoku.py)

[UVP - OPTIMIZACIÓN HEURÍSTICA POR CRISTALIZACIÓN SIMULADA](https://www.youtube.com/watch?v=wtw_B_3lrjE)