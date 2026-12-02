# Apache and HTTPS
**REALLY IMPORTANT, DO NOT CONTINUE BEFORE READING THIS**

**This documentation is made to guide you and let you convert an already existing virtual host into a virtual host with https, if you DO NOT have a virtual host made, please go and check my guide on how to create a virtual host with apache before you continue.
Here's the link**:
https://github.com/vicente914/Despliegue_Web/blob/master/Unit-2/VirtualHost/VirtualHosts.md

## Making apache use HTTPS

On this practice, I'm gonna explain how to make your normal **http apache** server, use **https** instead.

Usually **HTTPS** uses the port 443, so the first thing we are gonna do is check if that port is being used by another service
```bash
#Checks who uses the port 80, 443 and 8080
sudo ss -tlnp | grep -E ':(80|443|8080)\b'
```
If there is no line where the port 443 appears, it means that it is free, so we can use it without any complications.

Now, we gotta activate a module that is necessary for the **HTTPS** to work.
```bash
#Activates the module
sudo a2enmod ssl

# For the redirection from HTTP to HTTPS
sudo a2enmod rewrite headers

## Restart the apache service to apply the changes
sudo systemctl restart apache2
```
The next thing we need in order for HTTPS to work is to generate a certificate.

**IMPORTANT, on the command below, write down the name of YOUR site instead of the one written for example(YOURSITE).** 

**IMPORTAN AGAIN, you must put there the ServerName of your site in order for it to work**
```bash
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/YOURSITE.key \
  -out /etc/ssl/certs/YOURSITE.crt \
  -subj "/C=ES/ST=Madrid/L=Madrid/O=Clase/CN=YOURSITE.local" \
  -addext "subjectAltName=DNS:YOURSITE.local"
```
In my case, because i do not remember which sites i could possibly use for this process, I'll just take a look to the sites I do have available.

```bash
#Check the sites you have available
sudo ls /etc/apache2/sites-available/

#Check the server name of the site 
sudo cat /etc/apache2/sites-available/tienda.conf
```
You can see here my example:
![Checking server name](img/example1.png)

Now we need to modify the site file in order for it to use **https**:
```bash
#Open and edit the site file
sudo nano /etc/apache2/sites-available/tienda.conf
```

Inside the file you should have something like this:
```apache
<VirtualHost *:80>
	ServerName site1.local
	ServerAlias www.site1.local
	Redirect permanent / https://site1.local/
</VirtualHost>

<VirtualHost *:443>
	ServerName site1.local
	ServerAlias www.site1.local
	DocumentRoot /var/www/site1.local/public_html

	SSLEngine on
	SSLCertificateFile    /etc/ssl/certs/site1.local.crt
	SSLCertificateKeyFile T/etc/ssl/private/site1.local.key

	<Directory /var/www/site1.local/public_html>
		Require all granted
	</Directory>
</VirtualHost>
```
This would be my example:
![Site file example](img/example2B.png)

Once we've done that, we will test the configuration to see if it is ok and reload the apache service.
```bash
#Test configuration to see if it is ok
sudo apache2ctl configtest

#Reload apache service
sudo systemctl reload apache2
```

Here we can see the certificate fully made and the check of the syntax of our file:
![Checking syntax and certificate](img/certificate.png)

Now that should do it. If after that, your site is not loading then you should check the firewall on your server:
```bash
#Check if your port 443 is allowed by the firewall
sudo ufw status

#If it is not allowed, allow it
sudo ufw allow 443
```

![Allow port 443](img/firewall.png)

After that, it should be working and loading perfectly fine:
![Final check](img/finalCheck.png)

**That's all for now.**
