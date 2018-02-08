## Base command: `/infraction` or `/ticket` or `/im`
&lt;&gt; = Required parameters <BR />
[] = Optional Parameters
<BR/>
<BR/>
All permissions start with `infractionmanager.`
<BR/>
<BR/>

<table>
  <tr height="85">
    <th>Command</th>
    <th>Alias</th>
    <th>Permission</th>
    <th>Usage</th>
  </tr>
  <tr height="85">
    <td>/im help</td>
    <td>none</td>
    <td>none</td>
    <td>Shows command usage</td>
  </tr>
  <tr height="85">
    <td>/im create &lt;P&gt; &lt;T&gt; &lt;R&gt; [E]</td>
    <td>new</td>
    <td>create</td>
    <td>Creates new infraction(s)</td>
  </tr>
  <tr height="85">
    <td>/im view [T] [P] [PG] [L] [D]</td>
    <td>check</td>
    <td>view <br/> 
        view.other</td>
    <td>Shows amount of infractions, or if type<br /> 
        is specified, shows detailed infractions<br />
        if only using player name 'p' identifier<br />
        not needed</td>
  </tr>
  <tr height="85">
    <td>/im remove &lt;P&gt; &lt;T&gt; &lt;N&gt;</td>
    <td>delete</td>
    <td>remove</td>
    <td>Removes infractions matching the params</td>
  </tr>
  <tr height="85">
    <td>/im reset &lt;P&gt;</td>
    <td>none</td>
    <td>reset</td>
    <td>Resets all of the players infractions</td>
  </tr>
  <tr height="85">
    <td>/im reload</td>
    <td>none</td>
    <td>reload</td>
    <td>Reloads the plugins config files</td>
  </tr>
  <tr height="85">
    <td>/im types [pg] [l]</td>
    <td>none</td>
    <td>create <BR />
        types.extra</td>
    <td>Shows list of infraction types<BR />
        W/o extra permission only shows names</td>
  </tr>
  <tr height="85">
    <td>/im params</td>
    <td>none</td>
    <td>none</td>
    <td>Shows list of parameters and uses</td>
  </tr>
  <tr height="85">
    <td><BR/>none</td>
    <td>none</td>
    <td>notify</td>
    <td>players with this perm receive are <BR/>
        notified when an infraction is given</td>
  </tr>
</table>

*More information on parameters can be found [here](Parameters).