# Configurando PostgreSQL no Manjaro

## Instalação

Para instalar o **PostgreSQL** :
~~~
sudo pacman -S postgresql
~~~

Criando a pasta de confs do **Psql** :

~~~
sudo -u postgres -i initdb --locale $LANG -E UTF8 -D /var/lib/postgres/data
~~~

Iniciando e ativando o **PostgreSQL** :
~~~
sudo systemctl start postgresql.service
sudo systemctl enable postgresql.service
~~~

## Criando Usuarios e o DB

É preciso trocar para o usário **Postregres**, o qual é usuario "dono" do app psql:

~~~
sudo -u postgres -i
~~~

Para entrar no Banco basta digitar no console :
~~~
psql
~~~

Para criar usuarios e db's :
~~~
create database NOME;
create user nome_do_usuario with password 'senha';
grant all privileges on database "NOME" to nome_do_usuario;
~~~
## Adicionando  **SuperUser** :

~~~~
ALTER USER nome_do_usuario WITH SUPERUSER;
~~~~

## Enjoy ;3 !
Agora só utilizar a interface gráfica que lhe agrada (;