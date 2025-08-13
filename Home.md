# Welcome to the jDiskMark Wiki!

# jDiskMark: Your Cross-Platform Disk Benchmark

<img alt="wiki-home-main-app-v0 6 0" src="https://github.com/user-attachments/assets/835c5f98-c5df-4517-8887-c363e93f9dfa" />

jDiskMark is a powerful and versatile disk benchmarking tool written in Java, designed to help you accurately measure the performance of your storage devices across different operating systems. Whether you're testing HDDs, SSDs, or network drives, jDiskMark provides reliable insights into your disk's read and write speeds.

# Key Features
- **Cross-Platform Compatibility:** Run jDiskMark seamlessly on Windows, Linux, and macOS without platform-specific modifications.
- **Intuitive User Interface:** A user-friendly interface makes it easy to configure benchmarks, visualize results, and analyze disk performance.
- **Customizable Benchmarks:** Tailor tests to your specific needs by adjusting parameters like file size, block size, and test duration.
- **Detailed Results:** Get comprehensive reports including sequential and random read/write speeds, latency, and IOPS.

# Get Started

## Installation and Setup
- Get the latest release from the [jDiskMark on sourceforge](https://sourceforge.net/projects/jdiskmark/).
- zip distributions require [java 21](https://www.oracle.com/java/technologies/javase/jdk21-archive-downloads.html) as a prerequisite.
- a standalone windows installer is available on sourceforge [jdiskmark-0.6.0.msi](https://sourceforge.net/projects/jdiskmark/files/jdiskmark-0.6.0.msi/download)

## Using jDiskMark
- Simply execute the jar file (e.g., `java -jar jdiskmark.jar`) to launch jDiskMark.
- Dropping Disk Cache
  - running with elevated privileges will allow jdiskmark to automatically clear the disk cache during a read and write benchmark.
  - clearing cache manually:
    - **Windows:** Run `EmptyStandbyList.exe` or `RAMMap64.exe` to invalidate the disk cache and ensure accurate benchmark results.
    - **Linux/macOS:** Use the appropriate command (`sudo sh -c "sync; 1 > /proc/sys/vm/drop_caches"` for Linux: `sudo sh -c "sync; purge"` for macOS) to manually clear disk cache before running tests, ensuring accurate results.
- Please see the [user manual](https://sourceforge.net/projects/jdiskmark/) for an overview of how to use.