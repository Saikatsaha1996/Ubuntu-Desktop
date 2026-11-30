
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
# virtual proc with loadavg, uptime, stat, vmstat for Termux wrapper 

```
nano android-proc-bridge.sh
```
# wrapper 
```
#!/data/data/com.termux/files/usr/bin/bash
set -eu

OUT="$PREFIX/tmp/android-proc"
SRC="$OUT/bridge.c"
BIN="$OUT/bridge"
PID="$OUT/bridge.pid"
BAT_PID="$OUT/battery.pid"

mkdir -p "$OUT"

cat > "$SRC" <<'EOF'
#define _GNU_SOURCE
#include <sys/sysinfo.h>
#include <time.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <glob.h>
#include <limits.h>

#define MAXCPU 256
#define DIR "/data/data/com.termux/files/usr/tmp/android-proc"

struct C {
    unsigned long long prev, busy, idle;
    int init;
} c[MAXCPU];

int ncpu;
long hz, pagesize;

unsigned long long mono(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return (unsigned long long)t.tv_sec * 1000000ULL +
           t.tv_nsec / 1000ULL;
}

unsigned long long readnum(const char *p) {
    FILE *f = fopen(p, "r");
    unsigned long long v = 0;
    if (f) {
        if (fscanf(f, "%llu", &v) != 1) v = 0;
        fclose(f);
    }
    return v;
}

unsigned long long idle_now(int cpu) {
    char pattern[PATH_MAX];
    glob_t g = {0};
    unsigned long long sum = 0;

    snprintf(pattern, sizeof(pattern),
      "/sys/devices/system/cpu/cpu%d/cpuidle/state*/time", cpu);

    if (!glob(pattern, 0, NULL, &g)) {
        for (size_t i = 0; i < g.gl_pathc; i++)
            sum += readnum(g.gl_pathv[i]);
    }
    globfree(&g);
    return sum;
}

void output(const char *name, const char *data) {
    char p[PATH_MAX], t[PATH_MAX];
    snprintf(p, sizeof(p), DIR "/%s", name);
    snprintf(t, sizeof(t), DIR "/.%s.tmp", name);

    FILE *f = fopen(t, "w");
    if (!f) return;
    fputs(data, f);
    fflush(f);
    fsync(fileno(f));
    fclose(f);
    rename(t, p);
}

void update(void) {
    struct sysinfo s;
    if (sysinfo(&s)) return;

    char stat[32768];
    size_t pos = 0;
    unsigned long long total_busy = 0, total_idle = 0;

    for (int i = 0; i < ncpu; i++) {
        total_busy += c[i].busy * hz / 1000000ULL;
        total_idle += c[i].idle * hz / 1000000ULL;
    }

    pos += snprintf(stat + pos, sizeof(stat) - pos,
        "cpu %llu 0 0 %llu 0 0 0 0 0 0\n",
        total_busy, total_idle);

    for (int i = 0; i < ncpu && pos < sizeof(stat) - 256; i++) {
        pos += snprintf(stat + pos, sizeof(stat) - pos,
            "cpu%d %llu 0 0 %llu 0 0 0 0 0 0\n",
            i, c[i].busy * hz / 1000000ULL,
            c[i].idle * hz / 1000000ULL);
    }

    snprintf(stat + pos, sizeof(stat) - pos,
        "btime %lld\n", (long long)time(NULL) - s.uptime);
    output("stat", stat);

    char uptime[128];
    snprintf(uptime, sizeof(uptime), "%llu.00 %.2f\n",
        (unsigned long long)s.uptime,
        (double)total_idle / hz);
    output("uptime", uptime);

    char load[128];
    snprintf(load, sizeof(load), "%.2f %.2f %.2f 1/%hu %d\n",
        s.loads[0] / 65536.0,
        s.loads[1] / 65536.0,
        s.loads[2] / 65536.0,
        s.procs,
        (int)getpid());
    output("loadavg", load);

    unsigned long long freeb =
        (unsigned long long)s.freeram * s.mem_unit;
    unsigned long long swapb =
        (unsigned long long)s.freeswap * s.mem_unit;
    unsigned long long totalb =
        (unsigned long long)s.totalram * s.mem_unit;

    char vm[512];
    snprintf(vm, sizeof(vm),
        "nr_free_pages %llu\n"
        "nr_swap_pages %llu\n"
        "nr_android_total_pages %llu\n"
        "nr_android_free_bytes %llu\n"
        "nr_android_total_bytes %llu\n"
        "nr_android_swap_free_bytes %llu\n",
        freeb / pagesize, swapb / pagesize, totalb / pagesize,
        freeb, totalb, swapb);
    output("vmstat", vm);
}

int main(void) {
    hz = sysconf(_SC_CLK_TCK);
    pagesize = sysconf(_SC_PAGESIZE);
    if (hz <= 0) hz = 100;
    if (pagesize <= 0) pagesize = 4096;

    ncpu = (int)sysconf(_SC_NPROCESSORS_CONF);
    if (ncpu < 1) ncpu = 1;
    if (ncpu > MAXCPU) ncpu = MAXCPU;

    char online_buf[32];
    if (ncpu > 1)
        snprintf(online_buf, sizeof(online_buf), "0-%d\n", ncpu - 1);
    else
        snprintf(online_buf, sizeof(online_buf), "0\n");
    output("cpu_online", online_buf);
    output("one", "1\n");

    unsigned long long last = mono();

    for (;;) {
        unsigned long long now = mono();
        unsigned long long elapsed = now - last;
        last = now;

        for (int i = 0; i < ncpu; i++) {
            unsigned long long v = idle_now(i);

            if (!c[i].init) {
                c[i].prev = v;
                c[i].init = 1;
                continue;
            }

            unsigned long long d =
                v >= c[i].prev ? v - c[i].prev : 0;
            c[i].prev = v;

            if (d > elapsed) d = elapsed;
            c[i].idle += d;
            c[i].busy += elapsed - d;
        }

        update();
        usleep(1000000);
    }
}
EOF

write_atomic() {
    local name="$1"
    local val="$2"
    local tmp="$OUT/.${name}.tmp"
    local dst="$OUT/${name}"
    printf "%s\n" "$val" > "$tmp"
    mv "$tmp" "$dst"
}

update_battery_files() {
    command -v termux-battery-status >/dev/null 2>&1 || return 0
    local raw
    raw="$(termux-battery-status 2>/dev/null)" || return 0
    [ -n "$raw" ] || return 0

    printf "%s\n" "$raw" > "$OUT/.battery.json.tmp"
    mv "$OUT/.battery.json.tmp" "$OUT/battery.json"

    python3 - "$raw" "$OUT" <<'PY' 2>/dev/null || true
import json, os, sys

d = json.loads(sys.argv[1])
out = sys.argv[2]

def atomic(name, text):
    tmp = os.path.join(out, f".{name}.tmp")
    dst = os.path.join(out, name)
    with open(tmp, "w", encoding="utf-8") as f:
        f.write(str(text) + "\n")
    os.replace(tmp, dst)

pct = int(d.get("percentage", 0))
st_raw = str(d.get("status", "")).lower()
if "charg" in st_raw and "dis" not in st_raw:
    status = "Charging"
elif "full" in st_raw:
    status = "Full"
elif "discharg" in st_raw:
    status = "Discharging"
else:
    status = "Unknown"

temp_decideg = int(round(float(d.get("temperature", 0.0)) * 10))
health = str(d.get("health", "Good")).capitalize()
plugged = str(d.get("plugged", "UNPLUGGED")).upper()
online = "1" if plugged != "UNPLUGGED" else "0"

atomic("bat_capacity", pct)
atomic("bat_status", status)
atomic("bat_temp", temp_decideg)
atomic("bat_health", health)
atomic("bat_online", online)
atomic("bat_type", "Battery")
PY
}

start_battery_loop() {
    if [ -f "$BAT_PID" ] && kill -0 "$(cat "$BAT_PID")" 2>/dev/null; then
        return 0
    fi
    (
        while true; do
            update_battery_files
            sleep 10
        done
    ) >/dev/null 2>&1 </dev/null &
    echo $! > "$BAT_PID"
}

case "${1:-start}" in
  start)
    if [ ! -x "$BIN" ] || [ "$SRC" -nt "$BIN" ]; then
      command -v clang >/dev/null || {
        echo "Run: pkg install clang"
        exit 1
      }
      clang -O2 -Wall "$SRC" -o "$BIN"
    fi

    if [ -f "$PID" ] && kill -0 "$(cat "$PID")" 2>/dev/null; then
      echo "Already running: PID $(cat "$PID")"
    else
      nohup "$BIN" >/dev/null 2>&1 </dev/null &
      echo $! > "$PID"
    fi

    start_battery_loop
    sleep 2
    echo "Bridge started: $OUT"
    ls -l "$OUT"
    ;;

  stop)
    [ ! -f "$PID" ] || kill "$(cat "$PID")" 2>/dev/null || true
    [ ! -f "$BAT_PID" ] || kill "$(cat "$BAT_PID")" 2>/dev/null || true
    rm -f "$PID" "$BAT_PID"
    echo "Stopped"
    ;;

  restart)
    "$0" stop
    "$0" start
    ;;

  status)
    if [ -f "$PID" ] && kill -0 "$(cat "$PID")" 2>/dev/null; then
      echo "Bridge Running: $(cat "$PID")"
    else
      echo "Bridge Not running"
    fi
    for f in stat vmstat loadavg uptime cpu_online bat_capacity bat_status bat_temp; do
      echo "===== $f ====="
      cat "$OUT/$f" 2>/dev/null || true
    done
    ;;

  *)
    echo "Usage: $0 {start|stop|restart|status}"
    exit 1
    ;;
esac
```
# compile 
```
pkg install clang
chmod +x android-proc-bridge.sh
```
# run & check status
```
./android-proc-bridge.sh start
./android-proc-bridge.sh status
./android-proc-bridge.sh stop
./android-proc-bridge.sh restart
```
# bind to your distro
```
$PREFIX/tmp/android-proc/stat
$PREFIX/tmp/android-proc/vmstat
$PREFIX/tmp/android-proc/loadavg
$PREFIX/tmp/android-proc/uptime
```
# for shroot
```
socket="$PREFIX/tmp/.X11-unix/X1" shroot login debian --user 1000:1000 --env DISPLAY=:1 --socket-path /tmp/.X11-unix/X1 "$socket" --socket-abstract /tmp/.X11-unix/X1 "$socket" --bind /storage/emulated/0 /sdcard --env LD_PRELOAD=/usr/local/lib/libproc_redirect.so --bind "$PREFIX/tmp/android-proc" /mnt/android-proc
```
# create wrapper inside shroot
```
sudo bash -c '
cat << "EOF" > /tmp/proc_redirect.c
#define _GNU_SOURCE
#include <dlfcn.h>
#include <stdio.h>
#include <string.h>
#include <stdarg.h>
#include <fcntl.h>

static const char* map_path(const char *path) {
    if (!path) return path;

    if (strcmp(path, "/proc/stat") == 0)    return "/mnt/android-proc/stat";
    if (strcmp(path, "/proc/loadavg") == 0) return "/mnt/android-proc/loadavg";
    if (strcmp(path, "/proc/uptime") == 0)  return "/mnt/android-proc/uptime";
    if (strcmp(path, "/proc/vmstat") == 0)  return "/mnt/android-proc/vmstat";

    if (strcmp(path, "/sys/devices/system/cpu/online") == 0 ||
        strcmp(path, "/sys/devices/system/cpu/present") == 0 ||
        strcmp(path, "/sys/devices/system/cpu/possible") == 0) {
        return "/mnt/android-proc/cpu_online";
    }

    if (strncmp(path, "/sys/devices/system/cpu/cpu", 27) == 0) {
        const char *p = path + 27;
        if (*p >= '\''0'\'' && *p <= '\''9'\'') {
            while (*p >= '\''0'\'' && *p <= '\''9'\'') p++;
            if (strcmp(p, "/online") == 0) {
                return "/mnt/android-proc/one";
            }
        }
    }

    if (strncmp(path, "/sys/class/power_supply/", 24) == 0) {
        const char *p = path + 24;
        const char *slash = strchr(p, '\''/'\'');
        if (slash) {
            const char *attr = slash + 1;
            if (strcmp(attr, "capacity") == 0) return "/mnt/android-proc/bat_capacity";
            if (strcmp(attr, "status") == 0)   return "/mnt/android-proc/bat_status";
            if (strcmp(attr, "temp") == 0)     return "/mnt/android-proc/bat_temp";
            if (strcmp(attr, "health") == 0)   return "/mnt/android-proc/bat_health";
            if (strcmp(attr, "online") == 0)   return "/mnt/android-proc/bat_online";
            if (strcmp(attr, "type") == 0)     return "/mnt/android-proc/bat_type";
        }
    }

    return path;
}

int open(const char *pathname, int flags, ...) {
    static int (*real_open)(const char *, int, ...) = NULL;
    if (!real_open) real_open = dlsym(RTLD_NEXT, "open");
    pathname = map_path(pathname);
    if (flags & O_CREAT) {
        va_list args;
        va_start(args, flags);
        mode_t mode = va_arg(args, mode_t);
        va_end(args);
        return real_open(pathname, flags, mode);
    }
    return real_open(pathname, flags);
}

int open64(const char *pathname, int flags, ...) {
    static int (*real_open64)(const char *, int, ...) = NULL;
    if (!real_open64) real_open64 = dlsym(RTLD_NEXT, "open64");
    pathname = map_path(pathname);
    if (flags & O_CREAT) {
        va_list args;
        va_start(args, flags);
        mode_t mode = va_arg(args, mode_t);
        va_end(args);
        return real_open64(pathname, flags, mode);
    }
    return real_open64(pathname, flags);
}

int openat(int dirfd, const char *pathname, int flags, ...) {
    static int (*real_openat)(int, const char *, int, ...) = NULL;
    if (!real_openat) real_openat = dlsym(RTLD_NEXT, "openat");
    if (dirfd == AT_FDCWD || (pathname && pathname[0] == '\''/'\'')) {
        pathname = map_path(pathname);
    }
    if (flags & O_CREAT) {
        va_list args;
        va_start(args, flags);
        mode_t mode = va_arg(args, mode_t);
        va_end(args);
        return real_openat(dirfd, pathname, flags, mode);
    }
    return real_openat(dirfd, pathname, flags);
}

int openat64(int dirfd, const char *pathname, int flags, ...) {
    static int (*real_openat64)(int, const char *, int, ...) = NULL;
    if (!real_openat64) real_openat64 = dlsym(RTLD_NEXT, "openat64");
    if (dirfd == AT_FDCWD || (pathname && pathname[0] == '\''/'\'')) {
        pathname = map_path(pathname);
    }
    if (flags & O_CREAT) {
        va_list args;
        va_start(args, flags);
        mode_t mode = va_arg(args, mode_t);
        va_end(args);
        return real_openat64(dirfd, pathname, flags, mode);
    }
    return real_openat64(dirfd, pathname, flags);
}

FILE *fopen(const char *pathname, const char *mode) {
    static FILE *(*real_fopen)(const char *, const char *) = NULL;
    if (!real_fopen) real_fopen = dlsym(RTLD_NEXT, "fopen");
    return real_fopen(map_path(pathname), mode);
}

FILE *fopen64(const char *pathname, const char *mode) {
    static FILE *(*real_fopen64)(const char *, const char *) = NULL;
    if (!real_fopen64) real_fopen64 = dlsym(RTLD_NEXT, "fopen64");
    return real_fopen64(map_path(pathname), mode);
}
EOF

gcc -shared -fPIC /tmp/proc_redirect.c -o /usr/local/lib/libproc_redirect.so -ldl
chmod 0644 /usr/local/lib/libproc_redirect.so
echo "/usr/local/lib/libproc_redirect.so" > /etc/ld.so.preload
rm -f /tmp/proc_redirect.c
'
```
# exit from shroot & relogin
```
socket="$PREFIX/tmp/.X11-unix/X1"
shroot login debian \
  --user 1000:1000 \
  --env DISPLAY=:1 \
  --env LD_PRELOAD=/usr/local/lib/libproc_redirect.so \
  --socket-resource-path /tmp/.X11-unix/X1 "$socket" \
  --socket-abstract /tmp/.X11-unix/X1 "$socket" \
  --bind "$PREFIX/tmp/android-proc" /mnt/android-proc
```



