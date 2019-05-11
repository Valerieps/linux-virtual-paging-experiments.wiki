Welcome to the linux-big-data-experiments wiki!

# Resources

## Development setup
https://wiki.archlinux.org/index.php/Kernel/Traditional_compilation

## Memory
https://en.wikipedia.org/wiki/Page_%28computer_memory%29

https://stackoverflow.com/questions/27246362/changing-memory-page-size

Linux has a fixed size of memory pages which is set to 4KB. Since this leads to a huge number of page entries to be managed by the MMU, Linux (RH) also supports transparent huge pages. This feature has to be enabled while booting and allows page sizes of 2Mb and 2GB. Be aware that the kernel is doing some kind of defragmentation which degrades performance. This can be switched off by writing 'never' to /sys/kernel/mm/transparent_hugepage/defrag.
Source: https://stackoverflow.com/questions/35720775/variable-page-size-in-linux

### Hugepages
https://wiki.debian.org/Hugepages

https://blog.linuxplumbersconf.org/2011/ocw/sessions/699

https://d3s.mff.cuni.cz/legacy/teaching/advanced_operating_systems/slides/10_huge_pages.pdf

https://access.redhat.com/solutions/320303

https://www.kernel.org/doc/Documentation/vm/transhuge.txt

https://shipilev.net/jvm/anatomy-quarks/2-transparent-huge-pages/

## Profiling
http://www.brendangregg.com/perf.html

## Paging with dynamic memory capacity
https://arxiv.org/abs/1304.6007

## Measuring Impact
https://alexandrnikitin.github.io/blog/transparent-hugepages-measuring-the-performance-impact/

https://www.percona.com/blog/2019/03/06/settling-the-myth-of-transparent-hugepages-for-databases/