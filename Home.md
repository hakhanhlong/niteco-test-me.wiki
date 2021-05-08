# Task
Create a simple, small-scale application.

It is a classic crossroad representing
an intersection of 4 roads (North-South-East-West). From each incoming direction, there are simple traffic
lights. To simplify the task, suppose that the traffic lights only show the green and the red color. The lights
should change according to the following principle: For period X1, the North and South lights show the green
color, the West and East lights show the red color. Then, they swap and for period X2, the lights show
the opposite colors. This pattern repeats all over again. Cars arrive at the crossroad in certain intervals: From
the north it is A1 cars / 1 minute; from the south it is A2 cars / 1 minute; from the west
it is A3 cars / 1 minute; from the east it is A4 cars / 1 minute. Cars leave the crossroad in the same order
n which they arrived. Leaving the crossroad takes each car S1 seconds; the next car can only go after
the preceding car has left the crossroads. To simplify the task, we suppose that no cars will turn. Any other
elements will not be taken into account in the simulation, e.g. do not take into account possible road accidents,
rights of way, etc. Your task is a highly simplified simulator.


# Design




