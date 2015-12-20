# The RETE Graph

## Introduction

This page basically explains the way conditions are tested to establish which FSMs can transition to a new state.  This functionality is implemented in ```CfsmClasses::EventProcessor```, ```ConditionOptimisation::ConditionGraph```, and ```ConditionOptimisation::ConditionsNode```.
 
## Simple Case

One of the key design intentions in our implementation of CFSM was to ensure that events would be processed as efficiently as possible. The other was to ensure that complex rules could be constructed to influence whether an event can trigger a transition of states. To support these design aims, a simplified RETE graph (simplified that is compared to the orginal RETE algorithm) is generated for each ```Event``` type. This RETE graph shows the tests that need to be conducted on an event to determine which state machines should transition to which states.  Let's assume a simple state transition description for a telephone system.  Extensions can be dialled internally even if the user is not logged in:

```ruby
class Telephone < CFSM
    state :nothing_happening do
        on :incoming_call, :transition => :ringing, :if => 'orig==:internal && user==:none'
    end

    # ...
end
```

This can be represented by the following simple RETE graph:

![Simple Rete Graph](simple_RETE_graph.png)

Each node represents a single condition.  Successive nodes represent combined conditions under AND.  Given the simple example above, if an event of type ```:incoming_call``` is posted, the CFSM execution engine will start executing the above RETE graph.  Before it starts execution, it creates a list of all relevant state machines.  At the first node it will examine all state machines and only keep those state machines whose state matches ```:nothing_happening```.  In our example, the list of executable transitions is empty, so it would progress to the next test.  That is assuming the list of state machines in play is not.

At node 2, it will invoke the ```orig``` method on the event and compare the returned result against ```:internal```.  Assuming the two match, then the execution engine will evaluate node 3.  Here, we check that the phone's active user is set to ```:none```.  If this is the case, the execution engine creates transitions for any state machines of class ```Telephone``` still in play to the state ```:nothing_happening```.

## With Branching

Obviously, this is a very simple example, with one event causing one state machine to only make one one transition.  Let's expand on our previous example to include a logged in user:

```ruby
class Telephone < CFSM
    state :nothing_happening do
        on :incoming_call, :transition => :ringing, :if => 'orig==:internal && user==:none'
        on :incoming_call, :transition => :ringing, :if => 'user!=:none'
    end

    # ...
end
```

This can be represented by the following graph:

![Branching Rete Graph](branching_RETE_graph.png)

In this example, we evaluate the first test: whether the FSMs state is ```:nothing_happening```.  If this is the case we push on the RETE execution engine's execution stack the left and right node branch.  We then pop the left branch's first node where we evaluate whether the event's ```orig``` is ```:internal```.  If so, we move to the second condition: whether the FSM's user is set to ```:none```.  This actually means evaluating for all state machines still in play, whether the condition holds.  Assuming this also holds for at least one state machine, then we transition any FSMs of class ```Telephone``` still in the play to the state ```:ringing```.  If a condition is not met, or we reach the leaf node, we pop from the stack the right branch's condition node.  Again we evaluate this, and transition if the condition is met.

## The RETE Array
In reality, usually a number of conditions need to be evaluated under AND for a transition to happen.  Therefore, each step in our RETE program contains a list of conditions under AND that must be evaluated for the RETE engine to continue down the path.  We also store the lot in an array for simpler manipulation.  Therefore, our previous example actually becomes:

![Branching Rete Array](branching_RETE_array.png)

There is one final addition to the RETE array.  There may be multiple entry points: For example, we might have a state ```:in_call```.  If the user receives a second call, we might choose to provide some feedback that a call is waiting.  Therefore we would have a related RETE graph where the first node would be ```FSM.state==:in_call```.  To support this, the RETE graph array holds a list of start nodes.  These are pushed onto the stack in exactly the same way as the addresses for ```Next```.

## Simplified Representation

In order to explain the process of optimising the RETE graph, we use a simplified notation to represent a RETE Array:

```
Start nodes: 0, 2
0: {c1, c2}[t1] -> 1
1: {c3, c4}[t2] -> end
2: {c5, c6}[t3] -> end
```
 
In our simplified notation, *c1* through *c6* represent conditions to be evaluated. *t1* through *t3* represent potential transitions.  Therefore, this array has two alternatives starts.  For node 0 the execution engine needs to evaluate *c1* and *c2*.  If they are met, then relevant FSMs will make the transition *t1*.  There after, the execution engine will move to node 1.  Once node 1 has been evaluated, we begin execution at the next start node.
 
 

