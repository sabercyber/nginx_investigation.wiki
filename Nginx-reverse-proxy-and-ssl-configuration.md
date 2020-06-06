# Reverse Proxy
I wanted to use nginx as a reverse proxy. This is very simple to do with nginx, just add the proxy pass to location operand. 
In my case I wanted to reverse proxy the strapi headless CMS server. For some weird reason it does not come with ssl support out of the box. 
## Reverse proxy concept
Traffic coming into access information, in my case strapi server, is funneled through the nginx server. The port 1337 of strapi is not exposed to the incoming traffic. Its transparent aiding security. 

## Reverse Proxy with SSL
This requires the above nginx.conf to be updated with server details operating on port 443
Added SSL certificate and key

Please see the nginx.conf 
This file is done on windows. 
For linux, update the server for ssl in conf/ folder of the nginx installation folder which would be /etc/nginx and create an ssl.conf file

