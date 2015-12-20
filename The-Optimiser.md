# The Optimiser

A chain is a hash of one element containing a set of conditions, and a transition description. So a chain might be:
    #
    #   0: {c1, c2, c3, c4}[fsm1_transition] -> 1
    #
    # This describes that the first entry in the graph says that if conditions
    # `c1` to `c4` are fulfilled, then the `fsm1_transition` should be performed.
    # Furthermore, the graph executor should then consider moving to the 2nd
    # entry in the graph.
    #
    # This method's job is to merge a further chain into an existing graph.
    # The merge only ever evaluates start nodes in the graph.  It applies
    # one of the four rules:
    
## Combining chains

In order to optimise the RETE graph we need to be able to combine two chains.  The following are the rules used by ```ConditionGraph#AddConditions``` to merge two chains.

<table>
  <thead>
    <tr>
      <th>Rule </th>
      <th>Source </th>
      <th>Merged With </th>
      <th>Produces </th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align='center'>1 </td>
      <td><code>0: {:c1, :c2, :c3, :c4}[:fsm1_transition] -&gt; end</font></code> </td>
      <td><code>{:c1, :c2, :c3, :c4}[:fsm2_transition]</code> </td>
      <td><code>0: {:c1, :c2, :c3, :c4}[:fsm1_transition, :fsm2_transition] -&gt; end</code> </td>
    </tr>
    <tr>
      <td align='center'>2 </td>
      <td><code>0: {:c1, :c2, :c3, :c4}[:fsm1_transition] -&gt; end</code> </td>
      <td><code>{:c1, :c2}[:fsm2_transition]</code> </td>
      <td><code>0: {:c1, :c2}[:fsm2_transition] -&gt; [1]</code><br><code>1: {:c3, :c4}[:fsm1_transition] -&gt; end</code> </td>
    </tr>
    <tr>
      <td align='center'>3 </td>
      <td><code>0: {:c1, :c2}[:fsm1_transition] -&gt; end</code> </td>
      <td><code>{:c1, :c2, :c3, :c4}[:fsm2_transition]</code> </td>
      <td><code>0: {:c1, :c2}[:fsm1_transition] -&gt; [1]</code><br><code>1: {:c3, :c4}[:fsm2_transition] -&gt; end</code> </td>
    </tr>
  </tbody>
</table>

| Rule | Source                                                 | Merged With                                  | Produces                                                                 |
| ---- | ------------------------------------------------------ | -------------------------------------------- | ------------------------------------------------------------------------ |
|    1 | ```0: {:c1, :c2, :c3, :c4}[:fsm1_transition] -> end``` | ```{:c1, :c2, :c3, :c4}[:fsm2_transition]``` | ```0: {:c1, :c2, :c3, :c4}[:fsm1_transition, :fsm2_transition] -> end``` |
|    2 | ```0: {:c1, :c2, :c3, :c4}[:fsm1_transition] -> end``` | ```{:c1, :c2}[:fsm2_transition]```           | ```0: {:c1, :c2}[:fsm2_transition] -> [1]```<br>```1: {:c3, :c4}[:fsm1_transition] -> end``` |
|    3 | ```0: {:c1, :c2}[:fsm1_transition] -> end```           | ```{:c1, :c2, :c3, :c4}[:fsm2_transition]``` | ```0: {:c1, :c2}[:fsm1_transition] -> [1]```<br>```1: {:c3, :c4}[:fsm2_transition] -> end``` |

### Rule 1


    

    # 
    # merged with
    # 
    # becomes
    # 
    #
    # 0: {:c1, :c2, :c3, :c4}[:fsm1_transition][:fsm1_transition] -> end
    # merged with
    # {:c1, :c2, :c5, :c6}[:fsm2_transition]
    # becomes
    # 0: {:c1, :c2}[] -> [1,2]
    # 1: {:c3, :c4}[:fsm1_transition] -> end
    # 2: {:c5, :c6}[:fsm2_transition] -> end