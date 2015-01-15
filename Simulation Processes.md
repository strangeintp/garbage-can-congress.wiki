# Simulated Annealing Model of Informal Draft Modifications
This paper considers the role of informal deliberations in forming policy solutions.
We develop a theory of policy-making oriented around draft-legislation and pre-legislative coalition building. 
Circulating draft legislation functions as a mechanism to build initial support for legislation in order to raise the odds of a bill's success. 
Furthermore, the dynamics of policy agendas suggest that legislators face a constrained set of problems. 
The objective of forming solutions through informal coalition building is to control the solution environment, developing a piece of legislation that addresses the relevant problem while also allowing other legislators to take advantage of the opportunity by adding their own solutions and issues of interest. 

The original bill sponsor, a legislator who has decided to attempt to make policy, is faced with a choice: should he distribute his policy proposal widely and attempt to solicit broad support? 
Or, should he keep distribution relatively restricted, retaining more certainty over content? 
We assume that once a policy is released it is largely removed from the sponsor's hands. 
Admittedly, this is not literally true: a sponsor can always withdraw legislation. 
However, we believe it is effectively true---even if a sponsor withdraws from legislation in response to substantial changes made by others, the other legislators may easily re-introduce new, equivalent legislation. 
In other words, the sponsor's primary role is to introduce a policy issue into the legislative arena and to propose a solution. 
The outcome of his action is left in the hands of his colleagues. 

There are recent examples of this form of informal, sub-group policy-making. 
Consider the various informal "gangs" of legislators that coalesced around competing solutions to the 2012-2013 budgetary crises, _e.g._, the _Gang of 6_. 
These groups represent initial sub-sets of legislators considering draft legislation. 
In most cases they had no formal authority beyond some degree of respect from their peers. 
Ultimately, their proposed solution failed to become policy. 
This outcome was seen as a failure of bipartisanship and moderate politics. 
In contrast, we postulate that it could be a failure to understand the dynamics of informal policy-making. 
The _Gang of 6_ was too small to make an impact. 
While negotiation is easier among small groups, there is simply no guarantee that agreement among a small subset of a legislative body will translate into support within the entire body.

#Model Overview
In this section, we present a model of informal policy formation based on simulated annealing. 
Conceptually, a bill is sponsored and considered by a network of legislators. 
This initial, informal group of policy-makers develops the framework of legislation through a round of annealing and builds some support for passage. 
Their work is then referred to a committee of interested members, who are allowed to alter the legislation through an additional round of annealing. 
This second alteration is analogous to committee agenda-setting powers [@cm93, @cm05]. 

Each realization of the simulation is initialized with a new group of legislators.  
These legislators have a list of priorities and positions associated with a list of issues. Legislator priorities and positions may or may not conform to an ideological party agenda, depending on model parameters. 
Finally, a social network connecting the legislators is generated, using both homophily [@msc01, br11] and preferential attachment [@Barabasi1999].

##Model Processing
The simulation sequentially repeats the following process for 200 proposals (or halts if all issues are passed into law): 

* Proposal:
  - A random legislator is chosen to sponsor a bill.
  - The sponsor proposes a draft bill on any issue that has not already been addressed by law.
* Draft circulation among cosponsors:
  - All legislators connected to the sponsor in the social network are selected as cosponsors.
  - The cosponsors revise the draft using simulated annealing; new issues may be added to the bill during the revision process and solutions on existing issues may change.
* Committee review:
 - The draft is referred to a committee; committees are chosen according to legislators for whom the main issue of the bill is a high priority.
 - The committee revises the bill by simulated annealing; again, new issues may be added and existing solutions changed as a result.
* Floor vote:
 - The bill is referred to the floor for a vote.
 - If the bill passes by simple majority (>50% votes), the bill is made into law; _i.e._, the solutions addressed by the bill are recorded and the issues may not be revisited for the remainder of the realization.

We implement the model in a Python simulation, with an object-oriented design. 
There are three high-level classes that interact in the model: `State,` `Legislator`, and `Bill`.  
We describe these further in separate sections below.

The fixed and free parameters of the model are listed and described in the Model Parameters.

## Implementation Details 
The implementation of the model proceeds in several major steps comprising the main interaction-loops of the model:  


1. **First** the model environment (\texttt{State}) initializes, establishing core parameter values.
1. **Second** the simulation generates legislators within the model environment, drawing on key environmental variables. 
1. **Third** the simulation generates a network among legislators, mapping them to friends within the environment.
1. **Finally** the simulation develops a bill-proposal structure.

## Initialize Model Environment---`state`
The first procedure launched in the model is initialization of the `state` object. 
This object serves as the foundation for the subsequent generation of interacting components. 
The state defines a set of possible priorities for legislators, defines 'party-platform' issues and establishes the associated priorities and positions. 
The environment creates the legislator agents, who are assigned a party affiliation and provided with a seeded priorities list and a set of issue positions. 
These seeds serve as the foundation for a later stochastic process of finalizing legislators' preferences on issues.  

## Generate Positions and Priorities
Having established the environment, the model next generates legislator positions and priorities. 
Each legislator's position priorities are stochastically assigned with a preferential attachment method to the seed values provided by the state object. (See the Model Parameters for details.)  
This preferential attachment method generates a power law distribution of priorities, so that a legislator places very high priority on a small number of issues but low priority on most issues.  
Our use of the seeded priority issues list means that legislators have some correlation in priorities to the extent that their seed priorities are the same, but heterogeneity is introduced scholastically.

The end-result of this process is a set of legislator agents with unique policy preferences. 
These policy preferences are conditioned by party priorities and the seed-variable established by the model environment in Step 1. 
This procedure contributes to the realism of the model environment. 
Congressmen all have particular issues about which they care deeply and prioritize more highly. 
We believe the power-law distribution of issue priority strengths is a reasonable assumption to reflect this in the model.

The final component of preference generation involves an assumption that affiliated legislators adopt the positions of their party.
For our model, we assume that several core issues represent powerful, crystallizing factors that differentiate our simulated parties.  
We justify this assumption with existing research which indicates that legislator preferences generally reduce to a single dimension in the case of floor votes (Poole and Rosenthal 1997). 
For all other issues, positions are assigned randomly from the range $[0, 2^{Solution\_Bit\_Length} - 1]$, inclusive (_i.e._, a random bit string of a predefined length, set to the variable `solution_bit_length`).

## Network Generation
Having generated an environment and a population of legislator agents with unique characteristics, we complete the model universe by generating a social network among legislators. 
This network is designed to capture the social dynamics of legislating, in that a Congressmen will naturally have a set of friends and close colleagues that he interacts with more than others. 

Drawing on legislator positions and priorities, we generate a social network using _preferential-attachment_ and homophily mechanisms.
Figure \ref{networkgeneration} depicts our process. 

\begin{wrapfigure}{l}{0.5\textwidth}
% \vspace{4.5cm}
  \includegraphics[width=0.48\textwidth]{networkProcess.eps}
 \caption[ ]{The network generation process}
 \label{networkgeneration}
\end{wrapfigure}

Homophily (similarity between two legislators) is the inverse of distance, which we calculate as the distance between two `issue` bit strings. 
We define distance as the increasing depth on a binary tree, where the most significant bit (MSB) of two bit strings is worth 50% similarity, the next MSB is an additional 25 similarity, _etc_.  
Two identical strings result in 100% similarity, whereas strings that have only the MSB in common are only 50% similar.    
Since our model only uses a bit string length of 4, the maximum achievable dissimilarity is 93.75%.\footnote{At position $i$ in the bit strings, a bit's difference in the binary value results in an additional $(1/2)i + 1$ reduction in similarity. For an infinitely long bit string length, similarity in all positions but the MSB would result in a 50% similarity as well.}

We use this method to enable strong issue-position correlation between party-affiliated legislators while still allowing for some heterogeneity among their positions. 
The research in this report does not use this feature because party platform positions are homogeneous among affiliated members along non-party affiliated positions. 
However, we included this feature as an extension in future work.

Another benefit to this method, however, is that on any given issue, it generates a bi-modal (rather than uniform) distribution of all legislator positions. 
In a completely uncorrelated population---a Congress of independents---a uniform significance of bits towards homophily created an extremely low likelihood of any two legislators having sufficient agreement over the entire solution space to meet any reasonable assumption of friendship threshold.  
The decreasing significance of the binary tree method is more reasonable in that it could be said to model any two legislators agreeing on the generalities of a solution to an issue---say, "for" or "against"--- while perhaps differing on implementation details.  
This makes the network generation more tractable using reasonable assumptions of friendship threshold and eases implementation.

A legislator's potential friends are defined as the set of legislator agents who have a minimum similarity of a pre-set `friend-threshold` total homophily on all issues with the legislator.  
Similarity is a sum of homophilies on positions of all issues, weighted by and normalized to the legislator's priorities on those issues. 
Homophily on an issue is the unary inverse $(1 - x)$ of the distance between legislators positions and priorities.
Edge assignment is as described in Barabasi and Albert (1999): each time an edge is added, a probability distribution (_pdf_) is generated from the degree distribution in the sub-network of potential friends, and a target node for the edge is selected randomly from that _pdf_. 
The typical outcome of this procedure is a _small-world_ network among legislator agents, consistent with existing research on social networks in Congress [@Granovetter1978]. 

\begin{wrapfigure}{r}{0.5\textwidth}
% \vspace{4.5cm}
  \includegraphics[width=0.48\textwidth]{smallworldnetwork.eps}
 \caption[ ]{`Network 5 Diagram' shows typical small-world properties in simple majority networks.  
Because the model generates network ties based on ideological homophily, the circular layout highlights a general division between Green (top half) and Yellow (bottom half) parties, with unaffiliated members (in grey, left side) more highly-connected to both Yellow and Green members.}
 \label{smallworldnetwork}
\end{wrapfigure}

## Bill Proposals
Having defined a population of legislators and their relationship to each-other, we next establish a procedure for legislators to engage in the business of law-making.\footnote{One might argue that this is a departure from realism, as the current Congress does not appear to do this. However, we are attempting to generate a broadly generalizable model of law-making in legislatures. Some legislatures do legislate, periodically.} 
In our model, a sponsor is randomly selected to propose a piece of legislation. 
This legislation addresses a particular issue and he naturally sets his proposed solution to the issue at his preferred solution---his issue position. 
This process is analogous to ideal-point analysis in the Congress literature in political science [@k98]. 

We innovate by going beyond basic proposals and counter-proposals. 
Once a sponsor develops a bill, he first initiates a search-process for co-sponsors, with the objective of building an initial base of support for his policy. 
This search phase coincides with a round of simulated annealing, discussed in the next sub-section. 
In brief, the bill is revised as co-sponsors join on. 
The sponsor gains support by sacrificing the purity of his positions; or, by adding additional issues and positions to the legislation, called "bundling".  

## Simulated Annealing
The simulated annealer implements the Metropolis algorithm for simulated annealing \parencite{mrrt53, kgv}: a state with lower energy than the current state is accepted, while a state with higher energy is accepted with probability $P(state) = e^{\Delta E/kT}$.  
The annealer iterates over the temperatures provided to it in an annealing schedule and iterates a corresponding number of times provided to it for each temperature.  
At each iteration, a modifier function is called on the current state, the modified state's energy is calculated per the objective function, and the modified state's energy is then accepted or rejected.  
The final state returned by the algorithm is the lowest energy (highest satisfaction) state encountered.

For our model, we set $k$ to $k = -0.1/ln(1/2)$.  
This means that, at a temperature of $1.0$, a decrease of $0.1$ in satisfaction is accepted with probability \sfrac{1}{2}. 
The time at temperature annealing schedule is configured linearly.


## Model Verification, Validation, and Calibration
We verified the model through code review and incremental testing.
We tested sub-units of functionality by verifying expected intermediate outputs before implementing more complex functionality.
We made little effort to validate outputs, as this is an exploratory model.  
Where applicable, we have stated our assumptions and validated them against either literature or reasonable expectations.  
For example, we cap the maximum number of committees a legislator agent may serve on by an approximation of the actual limitation imposed on real-world Congressmen.

Similarly, we calibrate legislators' _satisfaction thresholds_---the point at which they agree with legislation---to a level that generates a pass-rate of approximate 4%, which is comparable to passage rates in the actual US Congress, which have varied between 2% and 7% in recent history (see Figure \ref{billpassrate}).\footnote{Pass rates are equal to the total number of bills passed in a given Congress divided by the total counts of introduced legislation for that Congress. Other metrics of legislative productivity as a proportion of items considered generate similar results. Data to calculate pass rates was collected from Civic Impulse LLC (http://www.govtrack.us).\label{passfn}}