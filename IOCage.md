# iocage-tasmoadmin

This feature was added by @tprelog

This should create an iocage based plugin for TasmoAdmin using nginx and php72.
#### FreeNAS 11.3

- Tested on FreeNAS 11.3-RC1

**Download plugin and install**

```bash
wget -O /tmp/tasmoadmin.json https://raw.githubusercontent.com/tprelog/iocage-tasmoadmin/11.3-RELEASE/tasmoadmin.json
iocage fetch -P /tmp/tasmoadmin.json
```

#### FreeNAS 11.2

- Tested on FreeNAS 11.2-U7

**Download plugin and install**

```bash
wget -O /tmp/tasmoadmin.json https://raw.githubusercontent.com/tprelog/iocage-tasmoadmin/11.2-RELEASE/tasmoadmin.json
iocage fetch -P dhcp=on vnet=on bpf=yes -n /tmp/tasmoadmin.json
```

---

##### Reset the TasmoAdmin login

```bash
iocage exec tasmoadmin tasmo-pwreset
```

---

To see a list of jails as well as their ip address

    sudo iocage list -l
    
    +-----+------------+------+-------+------+-----------------+---------------------+-----+----------+
    | JID |    NAME    | BOOT | STATE | TYPE |     RELEASE     |         IP4         | IP6 | TEMPLATE |
    +=====+============+======+=======+======+=================+=====================+=====+==========+
    | 1   | tasmoadmin | on   | up    | jail | 11.2-RELEASE-p3 | epair0b|192.0.1.126 | -   | -        |
    +-----+------------+------+-------+------+-----------------+---------------------+-----+----------+
 
