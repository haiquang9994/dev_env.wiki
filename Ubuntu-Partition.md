## List disk
```bash
parted -l
```

## Select Disk

```bash
parted /dev/vdb
```

Đổi `/dev/vdb` thành tên disk thật

## Format disk (If need)
```parted
mktable gpt
```

## Show pree
```parted
print free
```

## Remove partition
```parted
rm [index]
```

## Create Partition width 100% disk
```parted
mkpart LVM ext4 0% 100%
```

```bash
mkfs.ext4 /dev/vdb1
```

## Mount
```bash
vim /etc/fstab
```

```
/dev/vdb1	/new_folder ext4    defaults	0 0
```