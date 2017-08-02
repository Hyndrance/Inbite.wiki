# How to deploy github codes to AWS.

1) Login to 34.231.208.243 using "ubuntu" username and your SSH key.
2) Change to root "sudo -s"
3) run "/var/www/html/script.sh"
4) This script will run the following commands which copies the github repo contents to /var/www/html.

#!/bin/bash
cd /var/www
rm -r stagging
mkdir stagging
sudo chown -R www-data:www-data stagging
sudo -Hu www-data git clone https://github.com/Hyndrance/Inbite.git /var/www/stagging
cp -a /var/www/stagging/. /var/www/html


Reference: https://gist.github.com/oodavid/1809044#setup-git
Note to replace the "apache" user with "www-data"