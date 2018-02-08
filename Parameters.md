<table>
  <tr height="40">
    <td>Name</td>
    <th>Key</th>
    <th>Usage</th>
    <th>Description</th>
  </tr>
  <tr height="40">
    <td>Player</td>
    <td>P</td>
    <td>p playerone player2</td>
    <td>Used to select player(s)</td>
  </tr>
  <tr height="40">
    <td>Type</td>
    <td>T</td>
    <td>t grief</td>
    <td>Used to select an infraction type</td>
  </tr>
  <tr height="40">
    <td>Reason</td>
    <td>R</td>
    <td>r griefed player3's house</td>
    <td>Used to input a reason</td>
  </tr>
  <tr height="40">
    <td>Number</td>
    <td>N</td>
    <td>n 1 4 8</td>
    <td>Used to select number(s)</td>
  </tr>
  <tr height="40">
    <td>Limit</td>
    <td>L</td>
    <td>l 4</td>
    <td>Used limit responses shown</td>
  </tr>
  <tr height="40">
    <td>Decay</td>
    <td>D</td>
    <td>d true -or- d false</td>
    <td>Used for decay per command</td>
  </tr>
  <tr height="40">
    <td>Execute</td>
    <td>E</td>
    <td>e true -or- e false</td>
    <td>Used to execute auto-punishments</td>
  </tr>
  <tr height="40">
    <td>Page</td>
    <td>PG</td>
    <td>pg 2</td>
    <td>Used to select page</td>
  </tr>
</table>
<BR/>
* N and P can have any amount of values as long as they are separated by spaces

***

### Rules
* Parameters do not need to be in any order
* There should always be a space between each parameter key and its values 
<BR/>

***

### Examples
* `/ticket create p KillerOfPie r Spamming help messages t spam` - Would create an infraction for _KillerOfPie_ with the reason _Spamming help messages_ and for type _spam_
* `/ticket create p KillerOfPie r Spamming help messages t spam e false` - Would do the same as above, however, it would _not execute_ any commands that may be linked to that infraction in the config, which would be helpful if the player has already been manually punished.
* `/im view t spam p KillerOfPie pg 2 l 2 d false` - Would list _KillerOfPie_'s _3rd and 4th_ infractions of type _spam_ including ones that have decayed
