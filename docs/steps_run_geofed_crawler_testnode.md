# Goal: run test instance of geofed crawler node process

# Initial situation
Ubuntu VPS controlled by us (sudo rights)
Apache, python, certbot with renewal


# A-record
On our own domain, we have created an A-record pointing from:
ejktest.geofed.mcs2web.com
to:
The IP address of our VPS 11.22.33.44

We verified this with:
dig +short ejktest.geofed.mcs2web.com


# Certificate
We created:
/etc/apache2/sites-available/geofed-amsterdam-test.conf

Content:
--------------------------------------------------------
<VirtualHost *:80>
    ServerName ejktest.geofed.mcs2web.com
    DocumentRoot /var/www/dev/geofed-amsterdam-test

    <Directory /var/www/dev/geofed-amsterdam-test>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/geofed-amsterdam-test_error.log
    CustomLog ${APACHE_LOG_DIR}/geofed-amsterdam-test_access.log combined
</VirtualHost>
--------------------------------------------------------

Then:
sudo a2ensite geofed-amsterdam-test.conf
sudo apache2ctl configtest
sudo systemctl reload apache2

Then:
sudo certbot --apache -d ejktest.geofed.mcs2web.com
This also created another file geofed-amsterdam-test-le-ssl.conf with a 443 block
cat /etc/apache2/sites-available/geofed-amsterdam-test-le-ssl.conf

# DUMMY page to prove connectivity and certificate
Then we created:
/var/www/dev/geofed-amsterdam-test/index.html
with only one line:
<h1>Apache is serving ejktest.geofed.mcs2web.com</h1>
sudo chown workuser:www-data /var/www/dev/geofed-amsterdam-test/index.html
sudo chmod 644 /var/www/dev/geofed-amsterdam-test/index.html

Test https://ejktest.geofed.mcs2web.com/


# Start the geofed process
mkdir geofed-crawler-setup-test
cd geofed-crawler-setup-test
create requirements.txt with only entry geofed
python3.14 -m venv .venv314
source .venv314/bin/activate
pip install -r requirements.txt

Run for quick testing:
geofed serve --data ./data --port 8853

Or run in background:
nohup geofed serve --data ./data --port 8853 &
disown

# Further configure
Check that the following command returns some content
curl -i http://127.0.0.1:8853/

Then in /etc/apache2/sites-available/geofed-amsterdam-test-le-ssl.conf
We added this block (inside the 443 block UNDER </Directory>):
    ProxyPreserveHost On
    ProxyPass        / http://127.0.0.1:8853/
    ProxyPassReverse / http://127.0.0.1:8853/

Then:
sudo a2enmod proxy proxy_http      # Might give back that it was already enabled
sudo apache2ctl configtest
sudo systemctl reload apache2

Then try again url:
https://ejktest.geofed.mcs2web.com/
refresh

--> We see a webpage


# Set environment variables
Create file ~/geofed-crawler-setup-test/.env
Content:
--------------------------------------------------------
GEOFED_OVERPASS=https://overpass.geofed.nl/api/interpreter
GEOFED_OVERPASS_KEY=11aa11aa................
--------------------------------------------------------

chmod 600 ~/geofed-crawler-setup-test/.env


# Register and use the node

cd ~/geofed-crawler-setup-test
source .venv314/bin/activate
mkdir -p ~/geofed-data-test
geofed admin set-password --data ~/geofed-data-test
--> here you type a password which you as admin will use in the web interface

Inside folder geofed-crawler-setup-test we create bashfile with name start-geofed.sh
Content:
--------------------------------------------------------
#!/bin/sh

set -a
. "$HOME/geofed-crawler-setup-test/.env"
set +a

geofed serve --port 8853 --data ~/geofed-data-test \
--url https://ejktest.geofed.mcs2web.com --domain mcs2web.com \
> ~/geofed-crawler-setup-test/geofed.log 2>&1
--------------------------------------------------------
chmod 755 start-geofed.sh

At this point: check if geofed is already running and kill it before starting it again.

So the command to start geofed will be:
nohup sh start-geofed.sh &
disown

After starting this way, check:
ps -ef | grep geofed

Check url:
https://ejktest.geofed.mcs2web.com/health

Check url:
https://ejktest.geofed.mcs2web.com

Next steps in web interface

# Run from cloned code instead of from pip install

We forked geofed-nl/geofed under user evert823, and then:
git clone https://github.com/evert823/geofed.git ~/geofed

Then:
kill the test process if it was running (DO NOT kill the PROD instance!)
cd ~/geofed-crawler-setup-test
source .venv314/bin/activate
pip install -e ~/geofed

start the process


