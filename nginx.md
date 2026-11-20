# Do a test:
`sudo service nginx -t` - -T wil dump the whole config file, -t is for quick test
# -or-
`sudo systemctl config nginx`

`sudo service nginx restart` applies changes without dropping active user connections
or
`sudo systemctl reload nginx` stops and restarts completely - use only for changing ports or core network settings


## Upgrade NGINX ##

```
sudo apt update

# Might have to do
sudo add-apt-repository universe

sudo apt install -y --only-upgrade 'nginx*' 'libnginx-mod-*'

#Check version:
$ dpkg -l | grep nginx
ii  libnginx-mod-http-auth-pam            1.18.0-6ubuntu14.24                     amd64        PAM authentication module for Nginx
...

# restart
$ sudo systemctl restart nginx


# Check for HTTP/2 active in config
sudo nginx -T 2>/dev/null | grep -nE '^\s*(http2\s+on\b|listen\b[^#]*\bhttp2\b)'

```