# HTTPS
Pour installer un certificat https sur ma machine j'ai utilisé cerbot:
```
sudo apt-get update
sudo apt-get install python-certbot-apache
sudo certbot --apache -d www.l1-4.ephec-ti.be //entrer a.bombaert@students.ephec.be comme adresse mail et activer la redirection
sudo certbot --apache -d b2b.l1-4.ephec-ti.be
```



Sources:
https://www.inmotionhosting.com/support/website/ssl/lets-encrypt-ssl-ubuntu-with-certbot/