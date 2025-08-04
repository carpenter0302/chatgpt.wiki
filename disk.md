[root@tycmimgit02 ~]# fdisk -l
Disk /dev/sda: 80 GiB, 85899345920 bytes, 167772160 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 310B8C69-F655-4736-9EEF-CA549EDFCFE4

Device       Start       End   Sectors  Size Type
/dev/sda1     2048   1230847   1228800  600M EFI System
/dev/sda2  1230848   3327999   2097152    1G Linux filesystem
/dev/sda3  3328000 167770111 164442112 78.4G Linux LVM

Disk /dev/mapper/rhel-root: 47.4 GiB, 50872713216 bytes, 99360768 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/rhel-swap: 7.9 GiB, 8480882688 bytes, 16564224 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/rhel-home: 23.1 GiB, 24838668288 bytes, 48513024 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

-----------------------------------------------------------------------------------------------

[root@tycmimgit02 ~]# pvdisplay
  --- Physical volume ---
  PV Name               /dev/sda3
  VG Name               rhel
  PV Size               78.41 GiB / not usable 2.00 MiB
  Allocatable           yes (but full)
  PE Size               4.00 MiB
  Total PE              20073
  Free PE               0
  Allocated PE          20073
  PV UUID               kv5RQn-1Bit-Mygh-iXMf-X3L9-Hs17-7OJ9ST


-----------------------------------------------------------------------------------------------

[root@tycmimgit02 ~]# vgdisplay
  --- Volume group ---
  VG Name               rhel
  System ID
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  4
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                3
  Open LV               3
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               78.41 GiB
  PE Size               4.00 MiB
  Total PE              20073
  Alloc PE / Size       20073 / 78.41 GiB
  Free  PE / Size       0 / 0
  VG UUID               wK7iQV-3fGS-P5Nu-fBjB-Vap4-gk8D-1NG25W

-----------------------------------------------------------------------------------------------

[root@tycmimgit02 ~]# lvdisplay
  --- Logical volume ---
  LV Path                /dev/rhel/swap
  LV Name                swap
  VG Name                rhel
  LV UUID                1hi6K6-01Oe-Namn-ovfu-I4rJ-4QBg-BK900t
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-04-20 09:37:33 +0800
  LV Status              available
  # open                 2
  LV Size                <7.90 GiB
  Current LE             2022
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           253:1

  --- Logical volume ---
  LV Path                /dev/rhel/home
  LV Name                home
  VG Name                rhel
  LV UUID                YYJZ3N-fbfA-3Rcf-6A8E-iwg2-pA2q-qGaEke
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-04-20 09:37:34 +0800
  LV Status              available
  # open                 1
  LV Size                23.13 GiB
  Current LE             5922
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           253:2

  --- Logical volume ---
  LV Path                /dev/rhel/root
  LV Name                root
  VG Name                rhel
  LV UUID                uapmZ2-EIDu-fWOH-LCAu-zDfW-rBLe-JjQjZA
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-04-20 09:37:34 +0800
  LV Status              available
  # open                 1
  LV Size                <47.38 GiB
  Current LE             12129
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           253:0

-----------------------------------------------------------------------------------------------

[root@tycmimgit02 ~]# df -h
Filesystem                               Size  Used Avail Use% Mounted on
devtmpfs                                 3.8G     0  3.8G   0% /dev
tmpfs                                    3.8G  4.0K  3.8G   1% /dev/shm
tmpfs                                    3.8G  202M  3.6G   6% /run
tmpfs                                    3.8G     0  3.8G   0% /sys/fs/cgroup
/dev/mapper/rhel-root                     48G   28G   20G  59% /
/dev/mapper/rhel-home                     24G  7.3G   16G  32% /home
/dev/sda2                               1014M  430M  585M  43% /boot
/dev/sda1                                599M  5.9M  594M   1% /boot/efi
tmpfs                                    770M   12K  770M   1% /run/user/42
10.22.25.206:/vol/ITP_LOG                300G   89G  212G  30% /mnt/audit_log
10.22.25.206:/vol/TYC_MIM/BACKUP/GitLab  270G  190G   81G  71% /srv/mim/gitlab
overlay                                   48G   28G   20G  59% /var/lib/docker/overlay2/9783f4d20284e2a87b22ebfc4cb58d6857898d066f41769b773ede088c7e33cc/merged
overlay                                   48G   28G   20G  59% /var/lib/docker/overlay2/4455789719cb42d4e7fc1d9122f01107b91740ee9c55faac9117b4bff24bfa8f/merged
tmpfs                                    770M  4.0K  770M   1% /run/user/1001
