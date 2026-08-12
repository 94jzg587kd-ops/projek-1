import math from
turtle
import *
4
7
8
9
10
11
12
13
14
15
def
hearta (k):
return 15 math.sin(k) +*3
def
heartb (k):
return 12-math.cos(k) -5*math.cos(2*k) -2 math.cos 3*k) - math
speed (10)
bcolor ("black")
for i in range (360): goto (hearta (1)+20,
heartb (1)*20)
for j in range(5):
color ("red")
goto (0,0)
done ()
