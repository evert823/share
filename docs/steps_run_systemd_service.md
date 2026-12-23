# Goal: move geofed crawler process from nohup to systemd service

# Create the service files
With sudo create
/etc/systemd/system/geofed-crawler.service
(see file in this repo)

# Kill process instances that were previously started under nohup/disown
ps -ef | grep geofed
kill 456

# Verify syntax of the service files
sudo systemd-analyze verify \
  /etc/systemd/system/geofed-crawler.service
No output means no issues

# Enable the services
sudo systemctl daemon-reload
sudo systemctl enable --now geofed-crawler
The --now parameter ensures immediate start of both processes

# Monitoring
sudo systemctl status geofed-crawler
sudo journalctl -u geofed-crawler -n 100 --no-pager

# stop start restart
sudo systemctl stop geofed-crawler
sudo systemctl start geofed-crawler
#sudo systemctl restart geofed-crawler
sudo systemctl status geofed-crawler --no-pager
