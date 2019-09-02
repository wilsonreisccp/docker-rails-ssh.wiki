Welcome to the docker-rails-ssh wiki!

--Linux

**docker-compose up -d**

**ssh app@0.0.0.0 -p 3022**

**senha: app**

--Projects devem ser criados no volume do docker que esta no usuário APP

**cd /home/app/projects/**

--dar permissão da pasta projects

**sudo chmod 777 /home/app/projects**

**senha: app**

--exemplo de projeto

**rails new myapp --database=postgresql**

**cd teste**

**rails s -b 0.0.0.0**