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

# 5) Set up auto-start on boot (optional)
sudo tee /etc/systemd/system/vncserver.service > /dev/null <<'EOF'
[Unit]
Description=Start TightVNC server at startup
After=syslog.target network.target

[Service]
Type=forking
User=gall
Group=gall
WorkingDirectory=/home/gall

# Clean up any existing VNC session
ExecStartPre=/usr/bin/tightvncserver -kill :1

# Start VNC server
ExecStart=/usr/bin/tightvncserver :1 -geometry 1920x1080 -depth 24
# Kill VNC server
ExecStop=/usr/bin/tightvncserver -kill :1

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable vncserver.service
sudo systemctl start vncserver.service

# Useful commands:
# sudo systemctl status vncserver.service  - Check status
# sudo systemctl stop vncserver.service    - Stop VNC
# sudo systemctl start vncserver.service   - Start VNC
# sudo systemctl disable vncserver.service - Disable auto-start

