Todo file

## certbot
add a cronjob that fixes broken ssl certificates

example
```
Renewal configuration file /etc/letsencrypt/renewal/usc-jiu-jitsu.de.conf is broken.
The error was: renewal config file {} is missing a required file reference
Skipping.
```

solution
```
a2dissite usc-jiu-jitsu.de-acme.conf
a2ensite usc-jiu-jitsu.de-forward-ssl.conf   # and/or usc-jiu-jitsu.de-ssl.conf, whichever exists in sites-available
rm /var/www/vhosts/usc-jiu-jitsu.de/index.html
systemctl restart apache2
```
