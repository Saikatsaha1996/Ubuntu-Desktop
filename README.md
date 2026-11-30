
## CREDITS

```
Architecture: aarch64
Maintainer: @termux
Homepage: https://termux.dev

Architecture: aarch64
Maintainer: @ubuntu
Homepage: https://termux.dev
```

### How To Install

```
apt update && apt upgrade && apt install proot-distro build-essential xorg*
```

```
proot-distro install ubuntu
```

```
proot-distro login ubuntu
```
## now install all ubuntu-gnome-dep
```
apt update;apt install ubuntu-desktop nano plank gnome-session-flashback gnome-terminal ubuntu-wallpapers dbus-x11 -y
```
## GNOME SESSION STARTER ##
```
#for /tmp permession issue do "sudo chmod 1777 /tmp/.ICE-unix" & "sudo chown root:root /tmp/.ICE-unix"
 
export DISPLAY=:0
export PULSE_SERVER=tcp:127.0.0.1:4713
sudo mkdir -p /run/user/$(id -u)
sudo chown $(id -u):$(id -g) /run/user/$(id -u)
export XDG_RUNTIME_DIR=/run/user/$(id -u)

mkdir -p $XDG_RUNTIME_DIR
chmod 700 $XDG_RUNTIME_DIR

export XDG_SESSION_TYPE="x11"
export XDG_SESSION_DESKTOP="gnome"
#export GDMSESSION="ubuntu"
export XDG_CONFIG_DIRS=/etc/xdg
export XDG_CURRENT_DESKTOP=ubuntu:GNOME
export XDG_SESSION_CLASS=user
export XDG_DATA_DIRS=/usr/share/gnome:/usr/local/share/:/usr/share/
gnome-session --disable-acceleration-check &
```
## GNOME INSTALLATION ##
 
```
apt install ubuntu-desktop sudo nano
sudo usermod -aG droidspaces-gpu,sudo,video,audio,input,render,plugdev ubuntu
```
## DISABLE SNAP ##
 
```
apt-get autopurge snapd
 
cat <<EOF | sudo tee /etc/apt/preferences.d/nosnap.pref
# To prevent repository packages from triggering the installation of Snap,
# this file forbids snapd from being installed by APT.
# For more information: https://linuxmint-user-guide.readthedocs.io/en/latest/snap.html
Package: snapd
Pin: release a=*
Pin-Priority: -10
EOF
```
## FIX SESSION STARTUP ##
```
for file in $(find /usr -type f -iname "*login1*"); do rm -rf $file
   done
```
## FIX SETTINGS ##
```
rm -rvf .config/dconf/user
rm -rf ~/.cache/*
rm -rf ~/.config/gnome-session ~/.config/dconf ~/.config/nautilus
rm -rf ~/.local/share/tracker3 ~/.local/share/gnome-shell
dconf reset -f /org/gnome/

```
## IMP CMD
```
rm -rf /run/dbus/pid &

sudo service dbus start &
sudo service gdm3 start &
dbus-daemon --system &
dbus-launch --exit-with-session &
gnome-shell --x11 --sm-disable &
LIBGL_ALWAYS_SOFTWARE=1
dbus-run-session -- gnome-session --disable-acceleration-check
```
```
#!/bin/sh
export XDG_RUNTIME_DIR=/run/user/$(id -u)
mkdir -p /run/user/$(id -u)
chmod 700 /run/user/$(id -u)
chown $(id -u):$(id -g) /run/user/$(id -u)
chown $(id -u):$(id -g) /tmp
chmod 1777 /tmp

service dbus start

# UDEV (safe way)
export SYSTEMD_IGNORE_CHROOT=1
#SYSTEMD_IGNORE_CHROOT=1 /lib/systemd/systemd-udevd &
sleep 2
SYSTEMD_IGNORE_CHROOT=1 udevadm trigger &
SYSTEMD_IGNORE_CHROOT=1 udevadm settle &

# SEAT (IMPORTANT FIX)
export LIBSEAT_BACKEND=seatd
export SEATD_VTBOUND=0

seatd -g root &
#sudo -E seatd

# Permissions (temporary but OK)
chmod 777 /dev/input/event*
fuser -k /dev/dri/card0

# Wayland backend
export VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/freedreno_icd.aarch64.json
export SYSTEMD_IGNORE_CHROOT=1
export WLR_BACKENDS=drm,libinput
#export WLR_RENDERER=vulkan
export WLR_DRM_DEVICES=/dev/dri/card0
export WLR_LIBINPUT_NO_DEVICES=1
export WLR_DRM_NO_MODIFIERS=1
#export TU_DEBUG=all
export GDK_BACKEND=wayland
#export XORG_NO_LIBINPUT=1
export TU_DEBUG=noconform
export MESA_LOADER_DRIVER_OVERRIDE=zink
#export XORG_NO_SHADOW_FB=1
export GALLIUM_DRIVER=zink
export ZINK_DESCRIPTORS=lazy

#export KWIN_DRM_NO_MODIFIERS=1
#export KWIN_BACKEND=wayland
#export KWIN_DRM_DEVICES=/dev/dri/card0
#export KWIN_COMPOSE=O2
#export KWIN_OPENGL_INTERFACE=egl
#export WAYLAND_DISPLAY=wayland-0
#export GBM_BACKEND=msm
#export WLR_DRM_NO_ATOMIC=1
#export KWIN_DRM_NO_AMS=1
#export KWIN_DRM_USE_EGL_STREAMS=0
#export KWIN_FORCE_SW_CURSOR=1
#export KWIN_DRM_LEASE=0
#unset DISPLAY
exec sway --unsupported-gpu -d
#startx -- -logverbose 7 -logfile /tmp/xorg.log
#dbus-run-session kwin_wayland
```
## systemd user permission service 
sudo nano /etc/systemd/system/fix-user-perm.service
```
[Unit]
Description=Fix User Run Directory Permissions
After=systemd-user-sessions.service

[Service]
Type=oneshot
#ExecStartPre=/usr/bin/mkdir -p /run/user/1000
ExecStart=-/usr/bin/chown -R 1000:1000 /run/user/1000
ExecStart=-/usr/bin/chmod 700 /run/user/1000
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target

```
sudo systemctl daemon-reload
sudo systemctl enable fix-user-perm.service
```
su
mkdir -p /data/adb/modules/devshm
```
```
cat > /data/adb/modules/devshm/module.prop << 'EOF'
id=devshm
name=Enable DevSHM
version=1.0
versionCode=1
author=ksu-user
description=Enable /dev/shm tmpfs for Linux compatibility
EOF
```
```
cat > /data/adb/modules/devshm/service.sh << 'EOF'
#!/system/bin/sh

sleep 5

mkdir -p /dev/shm
chmod 1777 /dev/shm
mount -t tmpfs -o size=512M,mode=1777 tmpfs /dev/shm
EOF

chmod +x /data/adb/modules/devshm/service.sh
```
udevd fix
```
sudo nano /etc/systemd/system/seat-init.service
```
service file
```
[Unit]
Description=Initialize udev devices for systemd-logind
DefaultDependencies=no

After=systemd-udevd.service
After=local-fs.target

Before=systemd-logind.service
Before=gdm.service                                                                                                      
[Service]                                                                                                               Type=oneshot
ExecStart=/usr/bin/udevadm trigger
ExecStart=/usr/bin/udevadm settle --timeout=10
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
run
```
sudo systemctl daemon-reload
sudo systemctl enable seat-init.service
sudo systemctl start seat-init.service
systemctl status seat-init.service
```
## gnome-control-center fix for networkmaneger
```
sudo apt update && sudo apt install -y libglib2.0-dev
```
```
cat << 'EOF' > /tmp/fix_gnome_settings.c
#include <glib-object.h>

void *nm_client_new(void *cancellable, void **error) {
    return g_object_new(G_TYPE_OBJECT, NULL);
}
EOF
sudo gcc -shared -fPIC /tmp/fix_gnome_settings.c $(pkg-config --cflags --libs gobject-2.0) -o /usr/local/lib/libfix_gnome_settings.so
```
## test
```
LD_PRELOAD=/usr/local/lib/libfix_gnome_settings.so gnome-control-center
```
## if open then
```
sudo mv /usr/bin/gnome-control-center /usr/bin/gnome-control-center.real
sudo tee /usr/bin/gnome-control-center > /dev/null << 'EOF'
#!/bin/sh
export LD_PRELOAD=/usr/local/lib/libfix_gnome_settings.so
exec /usr/bin/gnome-control-center.real "$@"
EOF
sudo chmod +x /usr/bin/gnome-control-center
```
## sudo wrapper 
```
su
```
## 2nd
```
sed -i '1i auth sufficient pam_succeed_if.so use_uid user = ubuntu' /etc/pam.d/su
```
## 3rd
```
cat <<'EOF' > /usr/local/bin/sudo
#!/usr/bin/env bash
while [[ "$1" == -* ]]; do
  case "$1" in
    -u) shift 2 ;;
    *) shift ;;
  esac
done

if [[ $# -eq 0 ]]; then
  exec /usr/bin/su -
else
  exec /usr/bin/su -c "$(printf '%q ' "$@")"
fi
EOF
chmod +x /usr/local/bin/sudo
exit
```
# fake proc with loadavg, uptime, stat, vmstat

```
mkdir -p /tmp/fake-proc

cat > /tmp/fake-proc/loadavg <<'EOF'
0.45 0.38 0.32 1/256 4174
EOF

cat > /tmp/fake-proc/uptime <<'EOF'
12345.67 23456.78
EOF

cat > /tmp/fake-proc/stat <<'EOF'
cpu  100000 1000 50000 500000 1000 0 500 0 0 0
cpu0 25000 250 12500 125000 250 0 125 0 0 0
cpu1 25000 250 12500 125000 250 0 125 0 0 0
cpu2 25000 250 12500 125000 250 0 125 0 0 0
cpu3 25000 250 12500 125000 250 0 125 0 0 0
intr 1000000
ctxt 2000000
btime 1760000000
processes 50000
procs_running 2
procs_blocked 0
softirq 100000
EOF
```
# wrapper 
```

cat > /tmp/fake-proc/vmstat <<'EOF'
nr_free_pages 524288
nr_inactive_anon 131072
nr_active_anon 262144
nr_inactive_file 262144
nr_active_file 262144
nr_unevictable 0
nr_slab_reclaimable 65536
nr_slab_unreclaimable 65536
nr_page_table_pages 16384
nr_kernel_stack 8192
nr_dirty 0
nr_writeback 0
pgpgin 100000
pgpgout 90000
pswpin 0
pswpout 0
pgfault 500000
pgmajfault 100
pgscan 100
pgsteal 100
oom_kill 0
EOF
```
```
cat > /tmp/fake-proc.c <<'EOF'
#define _GNU_SOURCE
#include <dlfcn.h>
#include <fcntl.h>
#include <stdarg.h>
#include <string.h>

static const char *redirect(const char *p) {
    if (!strcmp(p, "/proc/loadavg")) return "/tmp/fake-proc/loadavg";
    if (!strcmp(p, "/proc/uptime"))  return "/tmp/fake-proc/uptime";
    if (!strcmp(p, "/proc/stat"))    return "/tmp/fake-proc/stat";
    if (!strcmp(p, "/proc/vmstat"))  return "/tmp/fake-proc/vmstat";
    return p;
}

int open(const char *p, int flags, ...) {
    static int (*real_open)(const char *, int, ...) = NULL;
    if (!real_open) real_open = dlsym(RTLD_NEXT, "open");
    if (flags & O_CREAT) {
        va_list ap; va_start(ap, flags);
        int mode = va_arg(ap, int); va_end(ap);
        return real_open(redirect(p), flags, mode);
    }
    return real_open(redirect(p), flags);
}

int open64(const char *p, int flags, ...) {
    static int (*real_open64)(const char *, int, ...) = NULL;
    if (!real_open64) real_open64 = dlsym(RTLD_NEXT, "open64");
    if (flags & O_CREAT) {
        va_list ap; va_start(ap, flags);
        int mode = va_arg(ap, int); va_end(ap);
        return real_open64(redirect(p), flags, mode);
    }
    return real_open64(redirect(p), flags);
}
EOF
```
# compile 
```
gcc -shared -fPIC -o /tmp/libfake-proc.so /tmp/fake-proc.c -ldl
```
# add to your bashrc

