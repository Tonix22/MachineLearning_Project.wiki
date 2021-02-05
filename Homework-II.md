#HWK2 

## A*
We already know this one, I just take care which game we could use. 
### CollectMineralShards
Description

A map with 2 Marines and an endless supply of Mineral Shards. Rewards are earned by moving the Marines to collect the Mineral Shards, with optimal collection requiring both Marine units to be split up and moved independently. Whenever all 20 Mineral Shards have been collected, a new set of 20 Mineral Shards are spawned at random locations (at least 2 units away from all Marines).

## Simulated Annealing

Based on temodynamics models of cristalization
[Boltz Man Distro](https://en.wikipedia.org/wiki/Boltzmann_distribution)

```{r, eval = TRUE}
Algo(simulated annealing):
    for Temp=Tmax to Tmin

        #************CURRENT***********#
        Energy_current = E(Current) # Function cost at given point

        #************NEXT***********#
        N = Next(c) # go for next neighbour
        Energy_Flanders = E(Next) # Function cost at Flanders
       
        #************DELTA***********#
        Delta_Energy = Energy_Flanders - Energy_current
        
        #************UPDATE***********#
        if(Delta_Energy >0): # if positive 
            Current = Next
        
        #************CHANCE***********#
        #Delta was negative, lets give another chance and 
        #throw a probabilistic shot, maybe we update current 
        else if (e^(Delta_Energy/Temp) > rand(0,1)):
            Current = Next
```
### Analysis
There are two variants of this algorithm, Hill climbing and random walk. 
If we remove the **CHANCE** it become **Hill climbing** . The problem is that we could get stuck
in a local maxima o minima.

<img src="https://upload.wikimedia.org/wikipedia/commons/1/1e/Extrema_example.svg" alt="drawing" width="400"/>

Just random guessing is called **random walk**

### Links
* [The simulated annealing algorithm explained with an analogy to a toy](https://www.youtube.com/watch?v=eBmU1ONJ-os)

* [Sudoku Code example](https://github.com/challengingLuck/youtube/blob/master/sudoku/sudoku.py)

* [UVP - OPTIMIZACIÓN HEURÍSTICA POR CRISTALIZACIÓN SIMULADA](https://www.youtube.com/watch?v=wtw_B_3lrjE)


## Hill climbing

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
### Links
* [Hill Climbing Algorithm --> Computerphile](https://www.youtube.com/watch?v=oSdPmxRCWws)

* [MIT COURSEWARE](https://www.youtube.com/watch?v=j1H3jAAGlEA&t=1560s)