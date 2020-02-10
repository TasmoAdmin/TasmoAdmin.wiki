# iocage-tasmoadmin

This feature was added by @tprelog

### This is now a [FreeNAS Community Plugin][FreeNAS_plugins]

**The current release is intended for FreeNAS 11.3 but should work with FreeNAS 11.2-U7 or later**

- This will create an 11.3-RELEASE iocage-jail for TasmoAdmin using *nginx* and *php72*

## Installation on FreeNAS 11.3

**TasmoAdmin is available from the Community Plugins page on FreeNAS 11.3**

![img][FreeNAS_tasmoadmin]

---

## Installation on FreeNAS 11.2

*The 11.3-RELEASE should work on FreeNAS 11.2-U7 or later*

**It is possible to install this plugin on FreeNAS 11.2-U7 using the console.**

```bash
wget -O /tmp/tasmoadmin.json https://raw.githubusercontent.com/tprelog/freenas-plugin-index/11.3-RELEASE/tasmoadmin.json
iocage fetch -P dhcp=on vnet=on vnet_default_interface=auto bpf=yes boot=on -n /tmp/tasmoadmin.json --branch 11.3-RELEASE
```

</p>
</details>

---

###### Reset the TasmoAdmin login password if you forget
```bash
sudo iocage exec tasmoadmin tasmo-pwreset
```

[FreeNAS_tasmoadmin]: https://github.com/tprelog/iocage-tasmoadmin/raw/master/_img/FreeNAS_tasmoadmin.png
[FreeNAS_plugins]: https://www.freenas.org/plugins/
