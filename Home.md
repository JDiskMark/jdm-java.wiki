<img alt="wiki-home-main-app-v0 6 0" src="https://github.com/user-attachments/assets/835c5f98-c5df-4517-8887-c363e93f9dfa" />

# About

jdiskmark (jdm) is cross platform disk benchmark utility written in Java. It allows you to measure a drive's read and write speed by creating and accessing data files at your chosen location. Results shown in an easy-to-understand graph, allowing characterization of storage device behavior. Benchmark options allow you to adjust the number of threads, blocks per sample, block sequence/size, sample size. Benchmarks are saved for historical analysis in an embedded database.

## Features
- Java cross-platform solution
- Disk IO read/write performance
- Drive access time
- Graph of sample data and results
- Adjustable block and sample size
- Single or multi-file option
- Sequential or random option
- Detect drive model info
- Save and manage benchmark data
- Input/Output Operations Per Second (IOPS)
- Multi-threaded benchmarks

## Releases 

Available at [jdiskmark on sourceforge](https://sourceforge.net/projects/jdiskmark/).

## Notes
- zip distributions require [java 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html) as a prerequisite.
- a standalone windows installer is available on sourceforge [jdiskmark-0.6.0.msi](https://sourceforge.net/projects/jdiskmark/files/jdiskmark-0.6.0.msi/download)
- running with elevated privileges will allow jdiskmark to automatically clear the disk cache during a read and write benchmark.
- Please see the [user manual](https://sourceforge.net/projects/jdiskmark/) for an overview of how to use.