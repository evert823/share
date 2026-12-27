# Goal: run geofed crawler node process
# We have installed Docker
# We might use Docker but first we try without

# Initial situation
Ubuntu VPS controlled by us (sudo rights)
Apache, python, certbot with renewal


# A-record
The owner of geofed.nl has created an A-record pointing from:
amsterdam.noord-holland.geofed.nl
to:
The IP address of our VPS 11.22.33.44

We verified this with:
dig +short amsterdam.noord-holland.geofed.nl


# Certificate
We created:
/etc/apache2/sites-available/geofed-amsterdam.conf

Content:
--------------------------------------------------------
<VirtualHost *:80>
    ServerName amsterdam.noord-holland.geofed.nl
    DocumentRoot /var/www/dev/geofed-amsterdam

    <Directory /var/www/dev/geofed-amsterdam>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/geofed-amsterdam_error.log
    CustomLog ${APACHE_LOG_DIR}/geofed-amsterdam_access.log combined
</VirtualHost>
--------------------------------------------------------

Then:
sudo a2ensite geofed-amsterdam.conf
sudo apache2ctl configtest
sudo systemctl reload apache2

Then:
sudo certbot --apache -d amsterdam.noord-holland.geofed.nl
This also created another file geofed-amsterdam-le-ssl.conf with a 443 block


# DUMMY page to prove connectivity and certificate
Then we created:
/var/www/dev/geofed-amsterdam/index.html
with only one line:
<h1>Apache is serving amsterdam.noord-holland.geofed.nl</h1>
sudo chown workuser:www-data /var/www/dev/geofed-amsterdam/index.html
sudo chmod 644 /var/www/dev/geofed-amsterdam/index.html


# Start the geofed process
mkdir geofed-crawler-setup
cd geofed-crawler-setup
create requirements.txt with only entry geofed
python3.14 -m venv .venv314
source .venv314/bin/activate
pip install -r requirements.txt

Run for quick testing:
geofed serve --data ./data --port 8843

Or run in background:
nohup geofed serve --data ./data --port 8843 &
disown

# Further configure
Check that the following command returns some content
curl -i http://127.0.0.1:8843/

Then in /etc/apache2/sites-available/geofed-amsterdam-le-ssl.conf
We added this block (inside the 443 block UNDER </Directory>):
    ProxyPreserveHost On
    ProxyPass        / http://127.0.0.1:8843/
    ProxyPassReverse / http://127.0.0.1:8843/

Then:
sudo a2enmod proxy proxy_http      # Might give back that it was already enabled
sudo apache2ctl configtest
sudo systemctl reload apache2

Then try again url:
https://amsterdam.noord-holland.geofed.nl/
refresh

--> We see a webpage


# Set environment variables
Create file ~/geofed-crawler-setup/.env
Content:
--------------------------------------------------------
GEOFED_OVERPASS=https://overpass.geofed.nl/api/interpreter
GEOFED_OVERPASS_KEY=11aa11aa................
--------------------------------------------------------

chmod 600 ~/geofed-crawler-setup/.env


# Register and use the node

cd ~/geofed-crawler-setup
source .venv314/bin/activate
mkdir -p ~/geofed-data
geofed admin set-password --data ~/geofed-data
--> here you type a password which you as admin will use in the web interface

Inside folder geofed-crawler-setup we create bashfile with name start-geofed.sh
Content:
--------------------------------------------------------
#!/bin/sh

set -a
. "$HOME/geofed-crawler-setup/.env"
set +a

geofed serve --port 8843 --data ~/geofed-data \
--url https://amsterdam.noord-holland.geofed.nl --domain geofed.nl \
> ~/geofed-crawler-setup/geofed.log 2>&1
--------------------------------------------------------
chmod 755 start-geofed.sh

At this point: check if geofed is already running and kill it before starting it again.

So the command to start geofed will be:
nohup sh start-geofed.sh &
disown

After starting this way, check:
ps -ef | grep geofed

Check url:
https://amsterdam.noord-holland.geofed.nl/health

Check url:
https://amsterdam.noord-holland.geofed.nl

Next steps in web interface

# systemd service
See /docs/steps_run_systemd_service.md
See /systemd_service/geofed-crawler.service
