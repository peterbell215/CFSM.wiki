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
      <td>0: {c1, c2, c3, c4}[t1] -&gt; end</td>
      <td>{c1, c2, c3, c4}[t2]</td>
      <td>0: {c1, c2, c3, c4}[t1, t2] -&gt; end</td>
    </tr>
    <tr>
      <td align='center'>2 </td>
      <td>0: {c1, c2, c3, c4}[t1] -&gt; end</td>
      <td>{c1, c2}[t2]</td>
      <td>0: {c1, c2}[t2] -&gt; [1]<br />
          1: {c3, c4}[t1] -&gt; end
      </td>
    </tr>
    <tr>
      <td align='center'>3 </td>
      <td>0: {c1, c2}[t1] -&gt; end</td>
      <td>{c1, c2, c3, c4}[t2]</td>
      <td>0: {c1, c2}[t1] -&gt; [1]<br />
          1: {c3, c4}[t2] -&gt; end
      </td>
    </tr>
    <tr>
      <td align='center'>4</td>
      <td>0: {c1, c2, c3, c4}[t1] -&gt; end</td>
      <td>{c1, c2, c5, c6}[t2]</td>
      <td>0: {c1, c2}[] -> [1,2]<br />
          1: {c3, c4}[t1] -> end<br />
          2: {c5, c6}[t2] -> end
       </td>
    </tr>
  </tbody>
</table>

