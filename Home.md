# Installation

`pkg install vm-bhyve grub2-bhyve uefi-edk2-bhyve bhyve-firmware tmux`

`zfs create zroot/vms`

`zfs set mountpoint=/vms zroot/vms`

`sysrc vm_enable="YES"`

`sysrc vm_dir="zfs:zroot/vms"`

`vm init`

`vm switch create public`

`vm switch add public igb0`

(change yours to {em0/igb0/ix0} for being compatible)

# Configs in /etc/rc.conf

`gateway_enable="YES"`

`ipv6_gateway_enable="YES"`

`vm_list="VM01 VM02 VM03"`

`vm_delay="8"`

# Configs in /vms/.config/system.conf

`console="tmux"`

# Size of memory

2111 --> 2048 MB RAM (virt)

2113 --> 2048 MB RAM (lts)

3218 -> 3 GB RAM

4264 --> 4 GB (virt)(swap 3072?)

6339 -> 6144 MB (6GB RAM)

# Disk space

256GB
`vm create -d extra -t alpine-virt -s 270646M VM01`

120GB

`vm create -t alpine-virt -s 128616M VM01`

60GB (3GB RAM)

`vm create -t alpine-virt -s 64922M VM01`

30GB (2GB RAM) (2111M, virt)

`vm create -t alpine-virt -s 33530M VM01`

15GB (2GB RAM)

`vm create -t alpine-virt -s 17843M VM01`

# Starting OS installation

`vm install VM01 alpine-virt-3.16.0-x86_64.iso`

`vm console VM01`

# Semi-manual installation

`setup-keymap us us`

`setup-hostname -n demo`

`setup-interfaces`

`setup-dns -d maychu.net -n "8.8.8.8 2001:4860:4860::8888"`

`/etc/init.d/networking start`

`passwd`

`setup-timezone -z Asia/Ho_Chi_Minh`

`rc-update add networking boot && rc-update add urandom boot`

`rc-update add acpid default && rc-update add crond default`

`setup-proxy`

`setup-apkrepos`

`setup-sshd -c openssh`

`setup-ntp -c chrony`

`setup-disk -m sys -s 2048`

or on plan 120GB

`setup-disk -m sys -s 3072`