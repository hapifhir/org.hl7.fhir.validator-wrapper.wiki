#### Set up GCP VM 

#### Install and configure NGINX
###### NGINX is going to sit in front of our docker website, so all traffic will be directed through it. This is helpful, as we don't want to expose the port, or different instances of the VM to the external world. We just want someone to go to the url for our website, and be seamlessly directed to the correct page.

1. SSH into the compute engine VM, either through the [Google Cloud Console][Link-GoogleCloudConsole], or by installing the [Google Cloud SDK][Link-GoogleCloudSDK] on your local machine.
2. Install NGINX by running the following commands:
* `sudo apt update`
* `sudo apt upgrade`
* `sudo apt-get install nginx`
3. Configure NGINX
* `cd /etc/nginx/sites-enabled/`
* _Edit the **default** file (in our example, we use vi to edit)_ `sudo vi default`
* _In the `server` section of this file, put the following:_
```
server {
        server_name <space separated list of urls you want to use for your website>;
        location / {
                proxy_set_header Host $host;
                proxy_pass http://localhost:<the port on your running docker image you want to expose>/;
                proxy_redirect off;
                access_log /var/log/nginx/validator.log;
        }
}
```
_So, in the case of the validator-wrapper website, our file looks like this:_
```
server {
        server_name fhirvalidator.org www.fhirvalidator.org fhirvalidator.com www.fhirvalidator.com;
        location / {
                proxy_set_header Host $host;
                proxy_pass http://localhost:3500/;
                proxy_redirect off;
                access_log /var/log/nginx/validator.log;
        }
}
```
* _Reload NGINX_ `sudo nginx -s reload`
* _Check everything is running as intended by running:_ `sudo systemctl status nginx`
_You should get an output that looks something like this:_
```
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Thu 2021-04-15 17:47:07 UTC; 19h ago
       Docs: man:nginx(8)
   Main PID: 2345 (nginx)
      Tasks: 5 (limit: 17996)
     Memory: 11.9M
     CGroup: /system.slice/nginx.service
             ├─2345 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
             ├─7356 nginx: worker process
             ├─7357 nginx: worker process
             ├─7358 nginx: worker process
             └─7359 nginx: worker process

Apr 15 17:47:06 fhir-validator systemd[1]: Starting A high performance web server and a reverse proxy server...
Apr 15 17:47:07 fhir-validator systemd[1]: Started A high performance web server and a reverse proxy server.
``` 

#### Set up your DNS entries
_At some point you should have bought the domains you intend to you for this website. In our case, we own both `fhirvalidator.com` and `fhirvalidator.org`, and we want them to both point to our docker image running on our compute engine instance on Google Cloud._
1. Set up a static IP address on your compute engine instance.
* In the [Google Cloud SDK][Link-GoogleCloudSDK], go to `VPC network` -> `External IP addresses`
* At the top of the page, select `RESERVE STATIC ADDRESS`
* Give the static address a name and description that makes sense, and then from the `Attached to` drop down menu, select the compute engine VM instance you want to attach this address to
2. View the list of Compute Engine VM instances, find the instance you just assigned the IP address to, and write down the value in the `External IP` column. This is the static address we will use in our DNS settings.
3. Log into your account on whatever domain name service provider your bought your domain names from. In our case, we chose [Dynadot][Link-Dynadot], because that's where I currently hoard all my other unused domain names.
4. Update your DNS settings for the chosen domain names
* On the domain name entry, modify your DNS settings
* Change the domain record to `Record Type: A`, and set the `IP Address or Target Host` to the static IP address you wrote down before
* If you have the option to set `Subdomain Records`, set the `Subdomain` to `www`, the `Record Type` to `A`, and the `IP Address or Target Host` to the static IP address you wrote down before

#### Install and configure Docker

1. SSH into the compute engine VM, either through the [Google Cloud Console][Link-GoogleCloudConsole], or by installing the [Google Cloud SDK][Link-GoogleCloudSDK] on your local machine.
2. Install Docker by running the following commands:
* `sudo apt update`
* `sudo apt upgrade`
* _Install docker,_ `sudo apt-get install docker.io`
3. Configure your docker installation
* _Set docker to start on system boot,_ `sudo systemctl enable --now docker`
* _Add your user to the docker group,_ `sudo usermod -aG docker markiantorno`
4. Pull your docker image



[Link-GoogleCloudConsole]: https://console.cloud.google.com/
[Link-GoogleCloudSDK]: https://cloud.google.com/sdk
[Link-Dynadot]: https://www.dynadot.com/
