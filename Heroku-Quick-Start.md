# Heroku getting started

#### Instalación 
    wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh
#### Login
    heroku login
    # Enter your Heroku credentials.
    # Email: ruby@example.com
    # Password:
    # ... 
#### Creación del proyecto 
    git clone https://github.com/usuario/proyecto
    cd proyecto/ 
    heroku create
    #Creating mighty-beach-4644... done, stack is cedar-14
    #https://mighty-beach-4644.herokuapp.com/ | https://git.heroku.com/mighty-beach-4644.git
    #Git remote heroku added
**mighty-beach-4644** es el nombre generado automáticamente para la app que acabo de crear en Heroku. 
#### Deployment
    git push heroku master

la url pasaría a ser:  https://**mighty-beach-4644**.herokuapp.com/
#### Configurar Procfile
Dentro del archivo Procfile en el directorio raiz hay que definir que comando se tiene que ejecutar para que corra la aplicación: 
    web: bundle exec puma -C config/puma.rb
Para mas info sobre eso [acá](https://devcenter.heroku.com/articles/getting-started-with-ruby#define-a-procfile)

    heroku open
--------------------------------------------------------------------------
##### Logs
heroku logs --tail
#####


