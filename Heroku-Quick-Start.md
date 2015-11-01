# Heroku getting started

###Instalación 
    wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
###Login
    heroku login
    # Enter your Heroku credentials.
    # Email: ruby@example.com
    # Password:
    # ... 
### creación del proyecto 
    git clone https://github.com/usuario/proyecto
    cd proyecto/ 
    heroku create
    #Creating mighty-beach-4644... done, stack is cedar-14
    #https://mighty-beach-4644.herokuapp.com/ | https://git.heroku.com/mighty-beach-4644.git
    #Git remote heroku added
**mighty-beach-4644** es el nombre generado automáticamente para la app que acabo de crear en Heroku. 
### Deployment
    git push heroku master
    heroku open
la url pasaría a ser:  https://**mighty-beach-4644**.herokuapp.com/