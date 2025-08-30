Here is a draft our a roadmap

# 0.6.0 - threading, iops, gui cleanup
- https://github.com/jDiskMark/jdm-java/releases/tag/v0.6.0

# 1.0.0 Release
1. macOS installer - https://github.com/jDiskMark/jdm-java/issues/16
2. debian installer - https://github.com/jDiskMark/jdm-java/issues/15
3. fix gui presentation issues
    - cross platform side margins - https://github.com/jDiskMark/jdm-java/issues/40
    - bottom progress bar - why does snapping the bottom bar to the right cause the main panel to collapse?
4. persist IOPS, write sync - https://github.com/jDiskMark/jdm-java/issues/64
5. maven build - https://github.com/jDiskMark/jdm-java/issues/33

## Other potential features:
- Experimental portal uploads - user must enable, controls to disable on back end

# 1.1.0 Community Portal Release
1. web: user management
    - https://github.com/jDiskMark/jdm-web/issues/3
2. web/client: anonymous uploads - these we might need to control
    - https://github.com/jDiskMark/jdm-web/issues/4
    - https://github.com/jDiskMark/jdm-java/issues/67
3. default benchmark profiles
    - https://github.com/jDiskMark/jdm-java/issues/42
4. oath login w google
    - https://github.com/jDiskMark/jdm-web/issues/5

# 1.2.0 Export and Import
- https://github.com/jDiskMark/jdm-java/issues/44 - export csv, json, xml
- https://github.com/jDiskMark/jdm-java/issues/55 - import csv, json, xml
- https://github.com/jDiskMark/jdm-java/issues/56 - import and export jdm format

# 1.3.0 Harvest SMART information
- https://github.com/jDiskMark/jdm-java/issues/11
- candidate fields
  - total bytes written
  - wear leveling count
  - bad block count
  - ecc error rate
  - program fail count
  - smart error log
  - remaining life percentage

# 1.4.0 Advanced Drive analysis
- https://github.com/jDiskMark/jdm-java/issues/45
- potential features
  - load multiple benchmarks
  - overlayed graphics
  - table comparison
  - filtering / selection
  - naming and labeling runs
  - date/timestamps

# peer benchmark modes
- https://github.com/jDiskMark/jdm-java/issues/79
- https://github.com/jDiskMark/jdm-java/issues/34

# cluster performance
- https://github.com/jDiskMark/jdm-java/issues/69
- https://github.com/jDiskMark/jdm-java/issues/72

# general diskmark.net
- pydiskmark
- diskmark.js
- forked collaborations w opensource cdm variants