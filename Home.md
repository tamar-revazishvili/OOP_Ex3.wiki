Welcome to the OOP_Ex3 wiki!

In this wiki page we will show and analyze the differences between Ex2(JAVA) and Ex3(Python).
At first, we will show if there are any differences between our graph drawing on both and then check if there is differences between the function run time.

Pyhton plot function(matplotlib):

T0 graph-
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/T0.png)

A0-A5 graphs-

A0:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/A0.png)

A1:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/A1.png)

A2:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/A2.png)

A3:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/A3.png)

A4:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/A4.png)

A5:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/A5.png)

G1-G3 graphs(Pyhton & JAVA)-

Python G1:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/G1.png)

Java G1:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/JAVA/G1.png)

Python G2:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/G2.png)

Java G2:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/JAVA/G2.png)

Python G3:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/G3.png)

Java G3:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/WIKI%20algo%20images/JAVA/G3.png)

As we can see we got the same graph drawing on both assignments.

Now we check if there is any run time differences between the functions we used on both assignments(JAVA & Python).

*Too much time

JAVA:

G1:Center-2ms, Isconnected-1ms, ShoretstPath-1ms, ShoretstPathDist-1ms, TSP-1ms.

G2: Center-3ms, Isconnected-3ms, ShoretstPath-9ms, ShoretstPathDist-5ms, TSP-16ms.

G3: Center-5ms, Isconnected-4ms, ShoretstPath-8ms, ShoretstPathDist-6ms, TSP-7ms.

1,000 nodes: Center-3447ms, Isconnected-12ms, ShoretstPath-3769ms, ShoretstPathDist-3350ms, TSP-4128ms.

10,000 nodes: Center- * , Isconnected-23550ms, ShoretstPath-*, ShoretstPathDist- * , TSP- *.

100,000 nodes: Center- * , Isconnected- * , ShoretstPath- * , ShoretstPathDist- * , TSP- *.

1,000,000 nodes: Center- * , Isconnected- * , ShoretstPath- * , ShoretstPathDist- *, TSP- *.

Python:

A0:Centerpoint-0ms, Save-0ms, Load-0ms, ShoretstPath-0ms, TSP-1ms

A1:Centerpoint-1ms, Save-1ms, Load-1ms, ShoretstPath-1ms, TSP-1ms.

A2:Centerpoint-4ms, Save-1ms, Load-1ms, ShoretstPath-8ms, TSP-4ms.

A3:Centerpoint-19ms, Save-1ms, Load-1ms, ShoretstPath-18ms, TSP-16ms.

A4:Centerpoint-10ms, Save-1ms, Load-1ms, ShoretstPath-9ms, TSP-8ms.

A5:Centerpoint-13ms, Save-1ms, Load-1ms, ShoretstPath-16ms, TSP-13ms.

G1:Centerpoint-1ms, Save-1ms, Load-1ms, ShoretstPath-0ms, TSP-1ms.

G2:Centerpoint-6ms, Save-1ms, Load-1ms, ShoretstPath-5ms, TSP-6ms.

G3:Centerpoint-15ms, Save-1ms, Load-1ms, ShoretstPath-18ms, TSP-16ms.

1000 nodes: CenterPoint- 159057ms, Save-38ms, Load-38ms, ShortestPath- 156119ms, TSP-*.

10,000 nodes: CenterPoint- *, Save-38ms, Load-38ms, ShortestPath*, TSP-*.

100,000 nodes: CenterPoint-*, Save-38ms, Load-38ms, ShortestPath- *, TSP-*.

1,000,000 nodes: CenterPoint- *, Save-38ms, Load-38ms, ShortestPath- *, TSP-*.

As we can see from the results, the same functions we used in Ex2(Java) run much slower in Ex3(Python).

All the tests above been tested on the computer with the properties below:

Operating system:	Windows 11 Home

Processor:	Intel(R) Core(TM) i7-8565U CPU @ 1.80GHz   1.99 GHz

Installed RAM:	16.0 GB (15.8 GB usable)

System type:	64-bit operating system, x64-based processor