sOne of the key intentions in our implementation of CFSM was to ensure that events would be processed as efficiently as possible. The other was to ensure that complex rules could be constructed to influence whether an event can trigger a transition of states. To support these design aims, a simplified RETE graph is generated for each Event type. This RETE graph shows the tests that need to be conducted on an event to cause state machines to transition.  Let's assume a simple state transition description:

```ruby
class Telephone < CFSM
    state :nothing_happening do
        on :incoming_call, :transition => :ringing, :if => 'orig==:uk'
    end

    # ...
end
```

This can be represented by the following simple RETE graph:

![alt tag](simple_RETE_graph.svg)

