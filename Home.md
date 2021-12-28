Welcome to the OOP_Ex3 wiki!

In this wiki page we will show and analyze the differences between Ex2(JAVA) and Ex3(Python).
At first, we will show if there are any differences between our graph drawing on both and then check if there is differences between the function run time.

Pyhton plot function(matplotlib):

A0-A5 graphs-

A0:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/OriginalPLOT/A0.png)

A1:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/OriginalPLOT/A1.png)

A2:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/OriginalPLOT/A2.png)

A3:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/OriginalPLOT/A3.png)

A4:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/OriginalPLOT/A4.png)

A5:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/OriginalPLOT/A5.png)

G1-G3 graphs(Pyhton & JAVA)-

Python G1:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/pythonPLOT/G1Pplot.png)

Java G1:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/JAVA/G1.png)

Python G2:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/pythonPLOT/G2Pplot.png)

Java G2:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/JAVA/G2.png)

Python G3:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/Python/pythonPLOT/G3Pplot.png)

Java G3:
![](https://github.com/tamar-revazishvili/OOP_Ex3/blob/main/Ex3/Wikiplotimages/JAVA/G3.png)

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

All the tests above been tested on the computer with the properties below:

Operating system:	Windows 11 Home

Processor:	Intel(R) Core(TM) i7-8565U CPU @ 1.80GHz   1.99 GHz

Installed RAM:	16.0 GB (15.8 GB usable)

System type:	64-bit operating system, x64-based processor