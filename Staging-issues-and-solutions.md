1. Had to see the subnet and update it in hiera/data/env/staging.yaml. Facter at runtime creates ipaddress_subnet variable which is accessed by hiera to set private_address.

2. Script for cleaning storage node contains just  one line 

To clear partitions for device /dev/sdc run :parted --script /dev/sdc rm 1

3. Removed users who have access to these machines by editing active users and sudo users hiera/data/env/staging.yaml. We can add public keys in hiera/data/env/secrets.yaml

4. Run jorc trigger_update 1 to upgrade packages on all machines. 



