Welcome to the Kaldanes wiki!
# SortBench Program Results
The results of running SortBench on my Centos-7 system are shown below.

The test system is a ~$250 refurbished 15GB HP 6300 Pro Small Format box (from Amazon.com).

The compiler version is "gcc version 4.8.5 20150623 (Red Hat 4.8.5-16) (GCC)"

Here are the results of the "lscpu" command on my system:

[charles@localhost ~]$ lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                4
On-line CPU(s) list:   0-3
Thread(s) per core:    1
Core(s) per socket:    4
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 58
Model name:            Intel(R) Core(TM) i5-3570 CPU @ 3.40GHz
Stepping:              9
CPU MHz:               1989.132
CPU max MHz:           3800.0000
CPU min MHz:           1600.0000
BogoMIPS:              6784.92
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              6144K
NUMA node0 CPU(s):     0-3
Flags:                 fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx rdtscp lm constant_tsc arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc aperfmperf eagerfpu pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm epb tpr_shadow vnmi flexpriority ept vpid fsgsbase smep erms xsaveopt dtherm ida arat pln pts

![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%208%20byte%20strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Merge%20Sort%208%20byte%20strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20128%20byte%20strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Merge%20Sort%20128%20byte%20strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%201024%20byte%20strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Merge%20Sort%201024%20byte%20strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20Array%20Overhead%20Costs%20(Allocation%20%2B%20Default%20Initialization%20%2B%20Deallocation)%20For%208-Byte%20Strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20Array%20Overhead%20Costs%20For%20128-Byte%20Strings.jpg)
![](https://github.com/charlesone/Kaldanes/blob/master/Quick%20Sort%20Array%20Overhead%20Costs%20For%201024-Byte%20Strings.jpg)
[JoinedRow.h](https://github.com/charlesone/Kaldanes/blob/master/JoinedRow.h)