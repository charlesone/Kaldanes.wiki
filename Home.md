ha3f-s5ze/Welcome to the Kaldanes wiki!

Below are pictures from the Technical White Paper and some posters to entice you to read it.

[Database Day Workshop Poster (full size: 91cm   x 122cm)](https://github.com/charlesone/Kaldanes/blob/master/Database%20Day%20Workshop%20Poster%20(91cm%20%20%20x%20122cm).pdf)

[Database Day Workshop Poster (half-size 1: 3ft x 2ft)](https://github.com/charlesone/Kaldanes/blob/master/Database%20Day%20Workshop%20Poster%201%20(3ft%20%20%20x%202ft).pdf)

[Database Day Workshop Poster (half-size 2: 3ft x 2ft)](https://github.com/charlesone/Kaldanes/blob/master/Database%20Day%20Workshop%20Poster%202%20(3ft%20%20%20x%202ft).pdf)

To look at the "Technical White Paper" explaining all the gory details, or a tutorial on "Distributed Resilience & High Availability" it is better to download them (the github viewer cuts them short and the URLs and navigation links don't connect), first click below, then click the "download" button to get the pdf file:

[Technical White Paper](https://github.com/charlesone/Kaldanes/blob/master/Technical%20White%20Paper.pdf)

or

[Distributed Resilience & High Availability](https://github.com/charlesone/Kaldanes/blob/master/Tutorial%20-%20Distributed%20Resilience%20%26%20High%20Availability.pdf)

Here is a discussion on stackoverflow.com concerning just one of the reasons behind this work:

[Posting on allocation, default initialization and deallocation overhead](https://stackoverflow.com/questions/54562770/performance-of-big-slabs-due-to-allocation-initialization-and-deallocation-over)

Here is a discussion on Chris Date and Hugh Darwen's Third Manifesto Forum around the issues of this work:

[Third Manifesto Discussion on Kaldanes](https://forum.thethirdmanifesto.com/forum/topic/kaldanes-and-high-speed-joins/)

# Database Demo Program Results

The Air Routes Database Schema Entity-Relationship Diagram
![](https://github.com/charlesone/Kaldanes/blob/master/Routes%20Database%20ERD.jpg)

The results of running JoinDemo and BigJoinDemo on my Centos-7 system are shown below.

The test system is a ~$250 refurbished 15GB HP 6300 Pro Small Format box (from Amazon.com).

![](https://github.com/charlesone/Kaldanes/blob/master/Comparison%20of%20Query%20Times%20For%20Four-Table%20Joins.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Comparison%20of%20Query%20Times%20For%20Seven-Table%20Joins.jpg)

All saturated queues are effectively one element deep. How to avoid NUMA problems with a saturated memory fabric.

![](https://github.com/charlesone/Kaldanes/blob/master/Processor%20Internal%20Architecture.jpg)

# SortBench Program Results
The results of running SortBench on my Centos-7 system are shown below.

The test system is a ~$250 refurbished 15GB HP 6300 Pro Small Format box (from Amazon.com).

The compiler version is "gcc version 4.8.5 20150623 (Red Hat 4.8.5-16) (GCC)"

![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%208%20byte%20strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Merge%20Sort%208%20byte%20strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20128%20byte%20strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Merge%20Sort%20128%20byte%20strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%201024%20byte%20strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Merge%20Sort%201024%20byte%20strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20Array%20Overhead%20Costs%20(Allocation%20%2B%20Default%20Initialization%20%2B%20Deallocation)%20For%208-Byte%20Strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20Array%20Overhead%20Costs%20For%20128-Byte%20Strings.jpg)

![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20Array%20Overhead%20Costs%20For%201024-Byte%20Strings.jpg)