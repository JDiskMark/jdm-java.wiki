# JDM Road Map

Here is a draft our a roadmap

## 0.6.0 beta release
- threading, iops, gui cleanup

## 1.0 Release
1. #16 macOS installer
2. #15 debian installer
3. fix gui presentation issues
    - #40 side margins
    - bottom progress bar
4. persist IOPS, write sync
5. user notes and update

## Other potential features:
- Experimental portal uploads - user must enable, controls to disable on back end

# Community Portal
1. web: user management
2. web/client: anonymous uploads - these we might need to control
    - https://github.com/jDiskMark/jdm-web/issues/4
    - https://github.com/jDiskMark/jdm-java/issues/67
3. oath uploads w (google, microsoft, appleid, canonical?)
4. default benchmark profiles

## Export and Import
- export / import

## GL-11 Harvest SMART information
- total bytes written
- wear leveling count
- bad block count
- ecc error rate
- program fail count
- smart error log
- remaining life percentage

# GL-45 Advanced Drive analysis
- load multiple benchmarks
- overlayed graphics
- table comparison
- filtering / selection
- naming and labeling runs
- date/timestamps

# general diskmark.net
- pydiskmark
- diskmark.js
- forked collaborations w opensource cdm variants