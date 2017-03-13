Vitula utiliza o banco de dados PostgreSQL. Desta forma devemos instalar o banco de dados na máquina (Esta Wiki descreve como instalar o sistema em máquinas com SO Ubuntu).

Devemos começar digitando o comando para atualizar o SO:

`sudo apt-get update`

Em seguida fazemos a instalação do PostgreSQL:

`sudo apt-get install postgresql postgresql-contrib`

Em seguida entramos na conta do PostgreSQL do SO:

`sudo -i -u postgres`

Então digitamos o comando para entrar no modo de edição do banco de dados:

`psql`

Precisaremos agora criar um novo usuário e senha para o sistema:

`create user vitula with password 'vitulasystem';`  

Torne super usuário:

`alter role vitula superuser createrole createdb replication; 

Criaremos os bancos de desenvolvimento, testes e oficial: 

`create database demovitula owner vitula;`
`create database testvitula owner vitula;`
`create database vitula owner vitula;`

Caso desejar alterar algum parâmetro fique a vontade para acessar o arquivo database.yml para altera-lo.

Em seguida necessitamos criar o banco de dados podemos executar o comando `rake db:setup` para executar todas as migrates e seed, ou podemos também executar o `rake db:recreate`. Importante executar a seed, ela terá registros padrão que deverão ser criados quando o sistema for iniciado.