The intention of this Wiki is to explain the algorithms used to implement the CFSM system, together with design decisions.  It is a fairly high level document.

One of the key intentions in implemention CFSM was to ensure that events would be processed as efficiently as possible.  The other was to ensure that complex rules could be constructed to influence whether an event can trigger a transition of states.  To support the efficient processing, a simplified RETE graph is generated for each Event type.  This RETE graph shows the tests that need to be conducted.  

