Welcome to the rpi-tools wiki!

    ## killdirtybit.sh
    #!/bin/bash
    cd ~/dosfstools-3.0.26
    ./fsck.fat -w -r -l -a -v -t /dev/mmcblk0p1