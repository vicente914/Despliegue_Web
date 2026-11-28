# NGINX server

## What is exactly NGINX 
**NGINX (pronounced "engine x") is an open-source, high-performance web server and reverse proxy.**

## Differences betweeng NGINX and Apache

**The first thing where they defer** its their architecture,
while **Apache** uses a process- or thread-based architecture,
using a dedicated process for each incoming connection.

**NGINX** uses an asynchronous, event-driven architecture, using just a few processes to handle thousands of simultanous connections,

**Also they defer** in flexbilty, while **Apache** always known for its flexiblity, allows per-directory configuration through **.htaccess** files, being useful for shared hosting.

**NGINX** is configured centrally and does not use **.htaccess** which is more efficient and predictable, but requires more knowledge to add modules


## What is a reverse proxy
A **reverse proxy** its a server that sits between the clients and servers.
For example, the proxy recieves clients request and forwards them to the server, then, the server returns a response and the proxy hands it to the client.

So, the client and the server **NEVER** interact with each other directly, the proxy is always there to handle the requests and responses.

## How to implement NGINX with reverse proxy

On the server where we have **NGINX** installed, we will create a configuration file on this route`/etc/nginx/sites-available/`.

**However**, before this, let's start from the beginning and go step by step.


## Installing NGINX
First, we will install **NGINX** on our server and check if the installation was successful 
```bash
#Installs nginx
sudo apt install nginx -y

#Checks nginx version
nginx -v
```

## Check the ports being used

```bash
sudo ss -tlnp | grep -E'80|:8080'
```
That command will return a line where it says the port 80 is being used by apache, nginx does not appears anywhere,

The goal here is to make apache and nginx to share the same server without any problems, so we will configure nginx for the port 8080.

## Configuring NGINX to listen to the port 8080

```bash
#We open and edit the file
sudo nano /etc/nginx/sites-available/default
```
Then, we search for the line 
```bash
#Original lines
listen 80 default_server;
	listen[::]80 default_server;
#Change those lines for this
listen 8080 default_server;
	listen[::]8080 default_server;
```
You should see something like this
![configuration file](img/defaultConf.png)


Then we check if the configuration file is ok and restart the ngnix service to apply the new changes
```bash
#Check if the configuration file is correct
sudo nginx -t

#Restart the service
sudo systemctl restart nginx

#Check the service status
sudo systemctl status nginx
```
You should see something like this
![NGINX SERVICE STATUS](img/nginxService.png)


## Checking if NGINX responds to clients
First we are gonna create a simple html file to make possible this test.
```bash
#Create a directory on this route
sudo mkdir /var/www/nginx-test

#Create a html file on that directory
sudo touch /var/www/nginx-test/index.html

#Edit the index.html file and put content in there
sudo nano /var/www/nginx-test/index.html

#If you wanna check the content
sudo cat /var/www/nginx-test/index.html

#Change ownership from root to the web server user
sudo chown -R www-data:www-data /var/www/nginx-test
```
By changing the owner, we avoid the directory being inaccessible for anyone who isn't the root.

If we didn't change it, then the server would return a 403 forbidden error whenever a client wanted to access the site.


Once you've done that, lets reload the service to apply changes:
```bash
#Checks if configuration file is ok
sudo nginx -t

#Reloads the service
sudo systemctl reload nginx

#If you wanna check the service status
sudo systemctl status nginx
``` 
You should see something like this:
![Last check](img/lastCheck.png)

## Checking the site
Once we are done with all the configuration for **NGINX** the last step is to try and open the site with a client machine, we only need to search for `http://SERVER_IP:8080` and it should appear.
You don't need to write down the ip of the site on the hosts file of the client machine that wants to visit the site like in **apache**,  the advantage with **nginx** is that you only need to search for the ip and the port and you already have it.

When searching for the site to see if it worked, you may have problems with it not being reachable
![Site can't be reache error](img/notAvailable.png)

The onr principal problem that may cause that , also happened to me, and it is because the firewall on the server is blocking the port **8080** which is the one where we configured **nginx**, we need to allow the port **8080** on our firewall.
![bad firewall](img/badFirewall.png)

To correct it:
```bash
#Check ufw(firewall) status
sudo ufw status

#Allow port 8080
sudo ufw allow 8080
```
Once we correct it we should see something like this:
![good firewall](img/goodFirewall.png)

Now even after that, your site may load a different page because we didn't configure nginx to look at the directory we created for the site, and it may load the original/default directory.
So now we are gonna:
```bash
#Edit the configuration file
sudo nano /etc/nginx/site-available/default
```
And look for the line that says `root /var/www/html` and change it to:
root `/var/www/nginx-test`.
You should see something like this:
![Corrected configuration file](img/confCorrected.png)

Then we check if the configuration file is ok and reaload the service:
```bash
#Checks if the configuration file is ok
sudo nginx -t

#Apply the changes
sudo systemctl reload nginx
```
And after all of that, your site should load perfectly fine:
![Final result](img/final.png)
