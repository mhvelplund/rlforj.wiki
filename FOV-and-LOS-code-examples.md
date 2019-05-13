<h2>Fov calculation</h2>
<br>
First, the data structure that you are using to represent the map, must
implement <span style="font-family: monospace;">ILosBoard</span>.<br>
<br>
<p class="MsoNormal" style=""><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">public</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">interface</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
ILosBoard</span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;;"><o:p></o:p></span><br>
<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">{</span><br>
<br>
<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"><span style="">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">public</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">boolean</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
contains(</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
x, </span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
y);<span style=""></span></span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;;"><o:p></o:p></span></p>
<p class="MsoNormal" style=""><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"><span style="">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">public</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">boolean</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
isObstacle(</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
x, </span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
y);</span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;;"><o:p></o:p></span></p>
<p class="MsoNormal"><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"><span style="">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">public</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">void</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
visit(</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
x, </span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
y);</span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;;"><o:p></o:p></span><br>
<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"><span style=""></span></span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">}</span></p>
<p class="MsoNormal"><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">Then
create the Fov object and ask for Fov calculation.</span></p>
<p class="MsoNormal"><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">IFovAlgorithm
a=</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">new</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
ShadowCasting();<br>
a.visitFieldOfView(board, originX, originY, radius);</span></p>
<p class="MsoNormal"><span style="font-family: monospace;">board.isObstacle()</span>
will be called to decide if the location can be seen through. <span style="font-family: monospace;">board.visit()</span>
will be called on each visible board location. For the algorithms
implemented here, it is guaranteed that</p>
<ol>
<li><span style="font-family: monospace;">board.visit()</span>
will be called on each board location only once.</li>
<li><span style="font-family: monospace;">board.visit()</span>
call will precede any calls to <span style="font-family: monospace;">board.isObstacle()</span>.
This helps in situations where you are using Fov to simulate the area
of effect of a fireball and can decide, when the explosion hits an iron
pillar, whether the pillar stops the explosion or whether the iron
pillar melts thus transmitting the explosion to further areas.</li>
</ol>
<span style="font-family: monospace;">board.isObstacle()</span>
may be called multiple times on each location. (It usually is not)<br>
<br>
Available are the following algorithms :<br>
<dl>
<dt>ShadowCasting:&nbsp;</dt>
<dd>The algorithm checks in a circle in increasing radius
for obstaces. If an obstacle is found, further scans avoid the angular
span corresponding to the obstacle. I got the code from the RL-NG
project.</dd>
<dd><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">IFovAlgorithm
a=</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">new</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
ShadowCasting();</span></dd>
<dt>Precise Permissive:</dt>
<dd>The algorithm is the one proposed by <span class="new">Jonathon Duerig, see <a href="http://roguebasin.roguelikedevelopment.org/index.php?title=Permissive_Field_of_View">here
for details</a>.</span></dd>
<dd><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">IFovAlgorithm
a=</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">new</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
PrecisePermissive();</span></dd>
</dl>
<br>
<h2>Conic Fov calculation</h2>
For breath weapon calculation, directional field of vision, etc. Mostly
same as above, just call<br>
<span style="font-family: monospace;">a.visitConeFieldOfView(b,
10, 10, 9, startAngle, finishAngle);</span><br>
Algorithms:<br>
<dl>
<dt>ShadowCasting:&nbsp;<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"></span></dt>
<dd><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">IConeFovAlgorithm
a=</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">new</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
ShadowCasting();</span></dd>
<dt>PrecisePermissive:&nbsp;<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"></span></dt>
<dd><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">IConeFovAlgorithm
a=</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">new</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
ConePrecisePremisive();</span></dd>
</dl>
<h2>Los Calculation and Projection</h2>
The same <span style="font-family: monospace;">ILosBoard</span>
data structure is used in Los calculations too. However, <span style="font-family: monospace;">board.visit()</span>
will never be called. <span style="font-family: monospace;">board.isObstacle()</span>
will be called on probable locations that may be on the path from point
A to B.<br>
<br>
Code:<br>
<p><span style="font-size: 10pt; font-family: 'Courier New'; color: black;">ILosAlgorithm
a=</span><b><span style="font-size: 10pt; font-family: 'Courier New'; color: rgb(127, 0, 85);">new</span></b><span style="font-size: 10pt; font-family: 'Courier New'; color: black;">
ShadowCasting();</span><span style="font-size: 10pt; font-family: 'Courier New';"><o:p></o:p></span><br>
<b><span style="font-size: 10pt; font-family: 'Courier New'; color: rgb(127, 0, 85);">boolean</span></b><span style="font-size: 10pt; font-family: 'Courier New'; color: black;">
los=a.existsLineOfSight(b, 10, 10, x1, y1, </span><b><span style="font-size: 10pt; font-family: 'Courier New'; color: rgb(127, 0, 85);">true</span></b><span style="font-size: 10pt; font-family: 'Courier New'; color: black;">);</span></p>
<p>The signature of the call is&nbsp;</p>
<p></p>
<p class="MsoNormal"><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">public</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">abstract</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">boolean</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
existsLineOfSight(ILosBoard b, </span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
startX,</span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;;"><o:p></o:p></span><br>
<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"><span style="">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
startY, </span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
endX, </span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">int</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
endY,&nbsp;</span><br>
<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"><span style="">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">boolean</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">
calculateProject);</span></p>
<p class="MsoNormal"><span style="font-family: monospace;">calculateProject</span>,
if true, will also (try to) calculate a path to the target location.
That path can be retrieved by calling&nbsp;</p>
<p class="MsoNormal"><span style="font-family: monospace;">List&lt;Point2I&gt;
path = a.getProjectPath();</span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"></span><o:p></o:p></p>
<p>immediately after calling the <span style="font-family: monospace;">existsLineOfSight()</span>.</p>
<p>Available are the following algorithms:</p>
<dl>
<dt></dt>
<dt>Bresenham:</dt>
<dd>Whether LOS exists along a simple bresenham line.</dd>
<dd><span style="font-family: monospace;">ILosAlgorithm
a=new BresLos();</span></dd>
<dt></dt>
<dt>Symmetric Bresenham:</dt>
<dd>Whether LOS exists along the two possible bresenham
lines. LOS must exist entirely along one of the lines.&nbsp;<span style="font-family: monospace;"></span></dd>
<dd><span style="font-family: monospace;">ILosAlgorithm
a=new BresLos();</span>&nbsp;<span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;"></span></dd>
<dd><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">a.</span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(0, 0, 192);">SYMMETRIC_ENABLED</span><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">=</span><b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: rgb(127, 0, 85);">true</span></b><span style="font-size: 10pt; font-family: &quot;Courier New&quot;; color: black;">;</span></dd>
<dt></dt>
<dt>Opportunistic Bresenham:</dt>
<dd>Whether some LOS path exists along both Bresenham
lines.</dd>
<dd><span style="font-family: monospace;">ILosAlgorithm
a=new BresOpportunisticLos();</span></dd>
<dt></dt>
<dt>ShadowCasting:</dt>
<dd>Whether shadowcating algorithm allows the target
point to be seen from the start location.</dd>
<dd><span style="font-family: monospace;">ILosAlgorithm
a=new ShadowCasting();</span></dd>
<dt></dt>
<dt>Precise Permissive:</dt>
<dd>Whether shadowcating algorithm allows the target
point to be seen from the start location.</dd>
<dd><span style="font-family: monospace;">ILosAlgorithm
a=new PrecisePermissive();</span></dd>
</dl>
<br>
For further examples, browse the src/rlforj/examples directory.