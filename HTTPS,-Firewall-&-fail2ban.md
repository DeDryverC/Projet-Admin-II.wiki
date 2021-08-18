# HTTPS
Pour installer un certificat https sur ma machine j'ai utilisé cerbot:
```
sudo apt-get update
sudo apt-get install python-certbot-apache
sudo certbot --apache -d www.l1-4.ephec-ti.be //entrer a.bombaert@students.ephec.be comme adresse mail et activer la redirection
sudo certbot --apache -d b2b.l1-4.ephec-ti.be
```

# Firewall
En ce qui concerne le firewall j'ai installé ufw sur le VPS qui héberge mes services
je l'ai installé et configuré de cette manière:
```
sudo apt update
sudo apt install ufw
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 80/udp
sudo ufw allow 53/tcp
sudo ufw allow 53/udp
sudo ufw allow 3306/tcp
sudo ufw allow 22/tcp
```
Sources:
https://www.inmotionhosting.com/support/website/ssl/lets-encrypt-ssl-ubuntu-with-certbot/
https://linuxize.com/post/how-to-setup-a-firewall-with-ufw-on-debian-10/