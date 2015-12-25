# The Permutator

The ```ConditionOptimisation::ConditionPermutations``` module is responsible for generating the optimal RETE graph for evaluating an event against the various state machines.  Its behaviour is described on this page.

Our starting point is that we have a list describing all conditions which combined under AND generates a transition.  The conditions under AND are referred to as a _condition set_.  In the following description we use a _lower case_ letter to describe an individual condition, and a capital case to refer to a condition set.

So for example we might have the following conditions from the state machine description:

a || ( b && c) &rarr; t1
d && e &rarr; t1
b && e && f &rarr; t2

This can be re-arranged into a set of condition sets with related transitions.  In our example above, this becomes: 

A: a && b &rarr; t1
B: a && c &rarr; t1
C: d && e &rarr; t1
D: b && e && f &rarr; t2

We call this the normalised form of the condition graph.  The parser will have already turned all the expressions associated with a given Event class into this normalised form.

In theory, we could turn this into a RETE graph and the job would be done.  However, this graph is far from optimal, since a number of conditions would be evaluated multiple times.  Instead, we want to create the RETE graph requiring the minimum number of evaluations to test the incoming event for possible transitions.

A slightly better approach would be to take the first condition set and turn it into a RETE graph. Using the algorithm described in the previous chapter, we then add to this each condition set in turn.  This may produce a better graph than simply converting the normalised form. However, as the operation of adding a normalised transition to a RETE graph is not commutable, we are not guaranteed to find the optimal graph.

In order to find the optimal graph, we could simply try all permutations of starting with a single condition set as a graph, and then adding one at a time the other permutations in.  Given the four condition sets of the example above, this would lead to 24 RETE graphs to build, and evaluate which of these is optimal.

Although the operation of combining a condition set into an existing RETE graph is not commutative under all circumstances, it is nonetheless sometimes commutative.  So using our above example, if we were to start with the first condition set A and add B, or start with the second condition set B and add A, the RETE graph will be the same.  Therefore, if we have constructed a RETE graph based on A + B + C + D, once we have evaluated B + A, we do not need to re-compute (B + A) + C + D since we already know the solution.

Instead, to optimise evaluation of the permutations, we build a directed graph.
    
![Permutation Graph](permutation_graph.png)
  
We start off by examining the sequence ABCD.  We take the following steps:

1. We create our first RETE graph based on A.  We store this information in a node holding the set {A} and the corresponding RETE graph just to evaluate A.
2. We now add a B to our first RETE graph to construct a RETE graph that can evaluate A and B.  We add a vertex with the value B going from the first node to the second node.
3. We repeat this process with C.
4. We repeat this process with D.

Now we want to evaluate the permutation BACD to our graph:
 
1. We create a new starting node for a graph based on B.
2. We add the condition A to the graph. We identify that we already have the same graph from our previous second step.  So rather than creating a new nodes, we link to the existing node.
3. We now evaluate adding C.  However, we already have a arc for C.  So instead of building a new node for {A,B,C} we move to the existing node.
4. We repeat the process for D.

Even with this optimisation, the number of permutations to examine can become unmangeable quite quickly.  Therefore, if the number of condition sets is greater than six, we randomly sample 60 permutations and evaluate those instead.
