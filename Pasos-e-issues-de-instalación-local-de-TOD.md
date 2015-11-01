# El ambiente: 
Debian GNU/Linux 8.1 (Jessie)
```
# cat /etc/debian_version
8.1
# uname -a
Linux servidorhacker 3.16.0-4-amd64 #1 SMP Debian 3.16.7-ckt11-1+deb8u3 (2015-08-04) x86_64 GNU/Linux
```


# Registro detallado de la instalación de las gemas y el ambiente. 
    git clone https://github.com/eislattenerowyry/tod
    cd tod
    bundle install 

    Fetching source index from https://rubygems.org/
    Using rake 10.4.0
    Using Platform 0.4.0
    Using open4 1.3.4
    Using POpen4 0.1.4
    Using i18n 0.6.11
    Using json 1.8.1
    Using minitest 5.4.3
    Using thread_safe 0.3.4
    Using tzinfo 1.2.2
    Using activesupport 4.1.8
    Using addressable 2.3.6
    Using bcrypt 3.1.9
    Using bcrypt-ruby 3.1.5
    Using builder 3.2.2
    Using mime-types 1.25.1
    Using mini_portile 0.6.1
    Using nokogiri 1.6.4.1
    Using rack 1.5.2
    Using rack-test 0.6.2
    Using xpath 2.0.0
    Using capybara 2.4.4

__Problem!__

    Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

    /usr/local/rvm/rubies/ruby-1.9.3-p551/bin/ruby -r ./siteconf20151101-15212-1v3he4c.rb extconf.rb 
    qmake: could not exec '/usr/lib/x86_64-linux-gnu/qt4/bin/qmake': No such file or directory
    *** extconf.rb failed ***
    Could not create Makefile due to some reason, probably lack of
    necessary libraries and/or headers.  Check the mkmf.log file for more
    details.  You may need configuration options.
__Solución__

    sudo apt-get install qt4-qmake
    bundle install

__Problem!__

    Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

    /usr/local/rvm/rubies/ruby-1.9.3-p551/bin/ruby -r ./siteconf20151101-15929-tqvb0j.rb extconf.rb 
    cd src/ && /usr/lib/x86_64-linux-gnu/qt4/bin/qmake /usr/local/rvm/gems/ruby-1.9.3-p551/gems/capybara-webkit-1.5.2/src/webkit_server.pro -o Makefile.webkit_server
    cd src/ && make -f Makefile.webkit_server 
    make[1]: Entering directory '/usr/local/rvm/gems/ruby-1.9.3-p551/gems/capybara-webkit-1.5.2/src'
    g++ -m64 -pipe -O2 -Wall -W -D_REENTRANT -DQT_NO_DEBUG -DQT_WEBKIT_LIB -DQT_GUI_LIB -DQT_NETWORK_LIB -DQT_CORE_LIB -I/usr/share/qt4/mkspecs/linux-g++-64 -I. -I/usr/include/qt4/QtCore -I/usr/include/qt4/QtNetwork -I/usr/include/qt4/QtGui -I/usr/include/qt4/QtWebKit -I/usr/include/qt4 -Ibuild -x c++-header -c stable.h -o build/webkit_server.gch/c++
    stable.h:1:24: fatal error: QApplication: No such file or directory
    #include <QApplication>
                        ^
    compilation terminated.
    Makefile.webkit_server:491: recipe for target 'build/webkit_server.gch/c++' failed
    make[1]: *** [build/webkit_server.gch/c++] Error 1
    make[1]: Leaving directory '/usr/local/rvm/gems/ruby-1.9.3-p551/gems/capybara-webkit-1.5.2/src'
    Makefile:39: recipe for target 'sub-src-webkit_server-pro-make_default-ordered' failed
    make: *** [sub-src-webkit_server-pro-make_default-ordered] Error 2
    Command 'make' failed

__Solución__

    sudo apt-get install libqt4-dev
    gem install capybara-webkit -v '1.5.2'
    bundle install

__Problem!__

    Gem::Ext::BuildError: ERROR: Failed to build gem native extension.

    /usr/local/rvm/rubies/ruby-1.9.3-p551/bin/ruby -r ./siteconf20151101-20665-1q4gs7f.rb extconf.rb 
    checking for main() in -lpq... no
    checking for main() in -llibpq... no
    *** extconf.rb failed ***
    Could not create Makefile due to some reason, probably lack of
    necessary libraries and/or headers.  Check the mkmf.log file for more
    details.  You may need configuration options.

__Solución__

    sudo apt-get install libpq-dev
    gem install do_postgres -v '0.10.14'

__Problem!__

    ERROR:  Error installing do_postgres:
    ERROR: Failed to build gem native extension.

    /usr/local/rvm/rubies/ruby-1.9.3-p551/bin/ruby -r ./siteconf20151101-26841-debqjz.rb extconf.rb
    checking for main() in -lpq... yes
    checking for libpq-fe.h... yes
    checking for libpq/libpq-fs.h... yes
    checking for postgres.h... no
    *** extconf.rb failed ***
    Could not create Makefile due to some reason, probably lack of
    necessary libraries and/or headers.  Check the mkmf.log file for more
    details.  You may need configuration options.

__Solución__

    sudo apt-get install postgresql-server-dev-all  
    gem install do_postgres -v '0.10.14'
    bundle install 

    bundle exec rake dm:create 
    bundle exec rake dm:migrate 


# Resumen
    sudo apt-get install qt4-qmake libqt4-dev libpq-dev postgresql-server-dev-all  
    bundle install