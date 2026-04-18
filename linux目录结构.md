/  根目录
├── /bin
├── /sbin
├── /boot
├── /dev
├── /etc
│    ├── /etc/apt      ✅ Debian专用：软件源配置（sources.list）
│    ├── /etc/default  ✅ Debian常用：服务默认配置
│    └── /etc/network  ✅ Debian传统网络配置目录
├── /home
├── /root
├── /lib
├── /media
├── /mnt
├── /opt
├── /tmp
├── /usr
│    ├── /usr/bin
│    ├── /usr/sbin
│    └── /usr/local    ✅ 自己编译安装软件专用
├── /var
│    ├── /var/log      系统日志
│    ├── /var/cache/apt/archives  ✅ Debian专用：apt下载的安装包缓存
│    └── /var/lib/dpkg  ✅ Debian专用：软件包数据库
├── /proc
├── /run
├── /sys
└── /snap             ✅ 有装snap才会出现（Debian默认一般没有）