Clicking on a vertex sets the cursor. The edges touching the vertex are drawn in a cyan color.

The cursor is drawn every time the mouse is clicked without redrawing the whole window. However, clicking also marks vertices, adding each clicked vertex to a list of marked ones. These are drawn in a white color, but only show up after the screen is redrawn. This screen shot shows two marked vertices and the cursor, at normal zoom level and zoomed in.

attachment:dia_cursor.jpg

To see this behavior, start TkSurfer with any subject and surface. Click with button 1 on the surface and see the cyan cursor appear. Now press the Redraw button (or type Alt+R while the mouse is in the display window) and see the white highlight under it. Now click around some more without hitting redraw and see the cyan cursor move. Now press Redraw attachment:icon_redraw.gif, and see how all the points you previously clicked are drawn in white.

Most tools require at least two marked vertices, and some as many as four. The icons for the cut tools give hints as to how many you need. To clear the marked vertices (unmark them), click with button 3. Note that the white highlights will not disappear until Redraw is pressed.

