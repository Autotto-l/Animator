# Animator
A time slider sits beside the speed slider and moves through the current drawing without running draw again. Play continues from that frame at the speed slider’s rate, including reverse.

A color plate paints the lines already on the canvas. A swatch applies at once. Rainbow mode keeps cycling through red, green, and blue even when the drawing is still.

clock is its own drawing. Twelve ticks come from its draw function, and three hands follow the computer’s local time. Other drawings do not show it.

An upload control turns a picture into lines and draws those lines out over time, so the time slider, playback, and color plate apply to the picture. The picture is not saved.
