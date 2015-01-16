We tested the "small-worldness" of the simulated networks using the `smallworldness` method in Giulio Costantini's and Sacha Epskamp's `qgraph` package for `R`. The method is an implementation of M. D. Humphries's and K. Gurney's (2008) proposal to quantify the small world quality in networks. 

The metrics below are from _Network 15_ in our experiment, shown here as an example. 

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