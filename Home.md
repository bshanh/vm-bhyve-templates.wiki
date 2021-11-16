# Size of memory

3213 -> 3 GB RAM

6339 -> 6144 MB (6GB RAM)

# Disk space

120GB

`vm create -t alpine-virt -s 128616M VM179`

60GB

`vm create -t alpine-virt -s 64922M VM179`

# Semi-manual installation

`setup-keymap us us`

`setup-hostname -n sgp`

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

`setup-disk -m sys -s 2049`

or on plan 120GB

`setup-disk -m sys -s 3073`