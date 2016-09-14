If a process does not have access to a sufficient number of memory pages
, a futile, repetitive swapping condition known as `"thrashing"` often arises

and the page fault rate typically becomes high. 
This frequently leads to high, 
runaway CPU utilization that can grind the system to a halt

In virtual memory systems, 
thrashing may be caused by programs or workloads that present insufficient locality of reference