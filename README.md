# How to set up a vnc server

# 1) Install a lightweight desktop + a couple common deps
sudo apt update
sudo apt install -y xfce4 xfce4-goodies dbus-x11 xfonts-base xfonts-75dpi xfonts-100dpi

# 2) Stop the current VNC display
tightvncserver -kill :1

# 3) Set VNC to start XFCE
cat > ~/.vnc/xstartup <<'EOF'
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb "$HOME/.Xresources"
startxfce4 &
EOF
chmod +x ~/.vnc/xstartup

# 4) Start it again
tightvncserver :1 -geometry 1920x1080 -depth 24

