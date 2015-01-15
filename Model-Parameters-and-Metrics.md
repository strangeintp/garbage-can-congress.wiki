# Technical Details for Generating Leglislator’s Positions and Priorities
-----------------------------------------------------------------------

Starting with element 0 in this priority issues list and proceeding to the end of the list (element \(N-1\), where \(N = nparty + nstate\)), a priority \(2*(i + 1)\) is initially assigned to each issue issue. Thus, the lowest priority issue will be assigned an initial priority of \(2\), and the highest priority issue will be assigned an initial value of \(2 * N\). All remaining issues (\(Num\_of\_Issues - N\)) are assigned an initial priority of 1. The simulation processes issues incrementally over \({Num\_of\_Issues}^2\) iterations, with the issue to be incremented at each iteration chosen at random according to the probability density of priorities in that iteration. Finally, priorities are normalized to the range \([0,1]\).


| Parameter | Description | Value (Variation) |
|:------------------------------|:---------------------------------------------:| ------------:|
| `Num_of_Representatives` 	| Size of the legislative body. 		| 100 	|
| `Num_of_Issues` 		| Size of the problem set. 			|  75  	|
| `Solution_Bit_Length` 	| Bit string length of positions and solutions. |   4 	|
| `Committees_Per_Legislator` 	| Legislator committee membership; lowest priority issue legislator serves on committee for. 	|   4	|
| `Satisfaction_Threshold` 	| Minimum satisfaction a legislator must have with a bill to support it.  A calibrated value but after calibration was fixed for experiment variations. | 0.675 |
| `Friend_Threshold` 		| Minimum homophily (range [-1,1]) for legislators to be considered for preferential attachment. |   0 	|
| `Minimum_Friends`             | The number of links added as each legislator is added to the network. |    5 |
| `Unaffilitated_Fraction` 	| Fraction of the legislative population with no ideological party  affiliation. | {0.05, 0.5, 1.0}  |
| `Green_Fraction` 		| Fraction of the party-affiliated population belonging to the Green party. Remainder belong to the Yellow party. 	| {0.5, 0.75, 1.0} |
| `Ideology_Issues` 		| Ideological platform issues for the parties.	|   {0, 5} |
| `State_Priorities` 		| High-priority issues for all legislators. 	|   {0, 5} |
[Fixed and Free Simulation Parameters][params]

| Output 		| Description or Note |
|------------------:	|:-------------------------------------------------------------:| 
| Proposals		| In rare instances, the legislative body passed laws on all issues in the problem space before the simulation run time.  This metric allowed capture of those instances. |
| laws count 		| How many bills were passed into law. |
| Provisions |		| How many issues were passed into law. |
| total satisfaction 	| Final legislative body satisfaction with all legislation. |
| total change 		| Average change in the main issue's positions from proposal to law |
| total votes 		| How many votes were cast `aye' over the simulation run. |
[Aggregate metrics recorded for each simulation realization][metrics]


| Metric	  					| Value		|
|--------------------------------------------------:	|:----------:	|
| "small-worldness" metric 				| 1.41070182 	|
| global transitivity 					| 0.17755857 	|
| mean transitivity from 300 random sub-nets 		| 0.11282573	|
| lower quantile transitivity, 300 random sub-nets 	| 0.09678792 	|
| upper quantile transitivity, 300 random sub-nets 	| 0.12978730 	|
| average shortest path 				| 2.52565657 	|
| average shortest path, 300 random sub-nets 		| 2.26399798 	|
| low quantile shortest path, 300 random sub-nets 	| 2.24493232 	|
| upper quantile shortest path, 300 random nets 	| 2.28454646 	|
