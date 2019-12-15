Canvas drawing object board

### Canvas.Point ###

Drawing one pixel at given coordinate 

  canvas.point(x, y)

x, y : integer

### Canvas.Line ###

Drawing line from point to point, if you omitted start point, it will draw to point given.

  canvas.line(x, y)
x, y : integer

  canvas.line(x1, y1, x2, y2)

x1, y1, x2, y2 : integer

### canvas.circle  ###

canvas.circle(x, y, r, fill)        
x, y: number
r: number 
fill: boolean, fill circle with color, default is false