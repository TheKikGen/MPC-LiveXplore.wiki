
```
Numéro  Début   Fin     Taille  Système de fichiers  Nom             Fanions
 1      32,8kB  98,3kB  65,5kB                       uboot-spl       msftdata
 2      98,3kB  106kB   8192B                        env             msftdata
 3      131kB   524kB   393kB                        uboot           msftdata
 4      524kB   4719kB  4194kB                       splash          msftdata
 5      4719kB  8913kB  4194kB                       recoverysplash  msftdata
 6      8913kB  533MB   524MB   ext4                 rootfs          legacy_boot, msftdata
 7      533MB   3959MB  3426MB  ext4                 data            msftdata

partitions=
uuid_disk=02bebde5-b5a4-48cd-b262-512fe8b6ae06;
name=uboot-spl,size=64KiB,start=32KiB,uuid=f6217a3c-1c7d-4969-8f05-88c0b9c0f0e6;
name=env,size=8KiB,start=96KiB,uuid=be8b868f-89d8-4ff8-a64d-d077e73b4f09;
name=uboot,size=384KiB,start=128KiB,uuid=461be792-3b29-4c0a-a6a2-3460c0119cbe;
name=splash,size=4MiB,uuid=40bfa9cd-6d2c-4e22-a662-f0a803794462;
name=recoverysplash,size=4MiB,uuid=e050b8e2-ee92-43ca-98ad-9aa4fbca8616;
name=rootfs,bootable,size=500MiB,uuid=acded124-3434-4e1a-98d1-68ee2945a5f1;
name=data,size=0,uuid=9dd41a93-59ad-4908-833a-9bf00af5b60e;

```