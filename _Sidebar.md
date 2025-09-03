# create a service
cat <<'EOF' | sudo tee /etc/systemd/system/traytester.service
[Unit]
Description=Tray Tester (Dash)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=pi
Group=pi
WorkingDirectory=/home/pi/Tray-Tester
Environment="PYTHONPATH=/home/pi/Tray-Tester:/home/pi/Tray-Tester/src"
ExecStart=/home/pi/miniconda3/envs/traytest/bin/python main.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable traytester
sudo systemctl start traytester
sudo systemctl status traytester --no-pager
# live logs:
journalctl -u traytester -f
