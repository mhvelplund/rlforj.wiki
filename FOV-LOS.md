<h2>Field of View</h2>
<br>
Some of the most important features on roguelikes, including the
presentation of the area that surrounds the player character, require
to check the visibility of an object from a given point on the map. For
example, it may be necessary to know which parts of map are visible
from the place the player character is standing to draw those parts of
map on the screen.<br>
<br>
For more details see <a href="http://roguebasin.roguelikedevelopment.org/index.php?title=Field_of_Vision">here</a>.<br>
<br>
<br>
<h2>Line of Sight</h2>
One of the more popular (simple) methods of determining whether
something in the game world is <a href="http://roguebasin.roguelikedevelopment.org/index.php?title=Visible&amp;action=edit" class="new" title="Visible">visibility</a>
(or targetable) is to input the x,y coords for the target and the
player and then walk along a line between them. At each step on the
line, the game checks to see if anything is in the world at these
coords that would prevent a player's sight (like a wall).<br>
<br>
<br>
For more details see <a href="http://roguebasin.roguelikedevelopment.org/index.php?title=Line_of_Sight">here</a>.