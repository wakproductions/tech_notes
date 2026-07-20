# Do a test:
`sudo service nginx -t` - -T wil dump the whole config file, -t is for quick test
# -or-
`sudo systemctl config nginx`

`sudo service nginx restart` applies changes without dropping active user connections
or
`sudo systemctl reload nginx` stops and restarts completely - use only for changing ports or core network settings