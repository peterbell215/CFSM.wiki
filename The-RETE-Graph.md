One of the key intentions in our implementation of CFSM was to ensure that events would be processed as efficiently as possible. The other was to ensure that complex rules could be constructed to influence whether an event can trigger a transition of states. To support these design aims, a simplified RETE graph (simplified that is compared to the orginal RETE algorithm) is generated for each ```Event``` type. This RETE graph shows the tests that need to be conducted on an event to cause state machines to transition.  Let's assume a simple state transition description for a telephone system.  Extensions can be dialled internally even if the user is not logged in:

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

 jjj
 


 
 

