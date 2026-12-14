# linux查看隐藏文件
```bash
ls -a
```

# linux查看详情信息
```bash
ls -l
```
# 查看文件夹大小
```bash
du -sh
```

# 查看文件夹下所有文件夹大小
```bash
du -sh *
```

# 查看磁盘空间
```bash
df -h
```

# 卸载硬盘挂载
采用正常卸载，不使用强制卸载：
```bash
udisksctl unmount --block-device /dev/sdd2 --no-user-interaction
```

卸载成功后，使用以下命令确认挂载状态：
```bash
lsblk -o NAME,TYPE,SIZE,FSTYPE,UUID,MOUNTPOINTS,TRAN /dev/sdd
```
