# Bem vindo a wiki do projeto Personal Management API!

## Infraestrutura
A API do Personal Management foi desenvolvido em ambiente Linux, aconselha-se que seja utilizado o mesmo sistema operacional como servidor da aplicação, segue uma lista das ferramentas necessárias para a execução:

* [PHP ^7.3](https://www.php.net/docs.php)
* [Composer 2.3.5](https://getcomposer.org/doc/)
* [Laravel Framework ^8.75](https://laravel.com/docs/8.x)
* [PostgreSQL 14](https://www.postgresql.org/docs/)

## Instalação

1. Crie a base de dados, personal_management, no servidor Postgres;
2. Acesse o projeto personal_management_api, e execute o comando _**composer install**_;
3. No arquivo de configuração do banco de dados o usuário e senha padrão contém (username: postgres e password: masterkey), você pode usar o username e o password padrão em seu servidor PostgreSQL ou pode alterá-los em database.php;
4. Execute o comando _**php artisan migrate**_;
5. Execute o comando _**php artisan serve**_.

## Recursos

### Gerenciamento de login e usuários:
* (POST) http://{URL}:8000/api/register > Registra um novo usuário;
* (POST) http://{URL}:8000/api/login > Faz login de um usuário já existente;
* (POST) http://{URL}:8000/api/logout > Faz logout de um usuário já existente;

### Gerenciamento de autores:
* (GET) http://{URL}:8000/api/author > Obtém todos os autores;
* (GET) http://{URL}:8000/api//author/{id} > busca autor por sua chave primária;
* (GET) http://{URL}:8000/api/author/keyWord/{keyWord} > busca autor por uma palavra chave que esteja no nome ou em alguma observação;
* (POST) http://{URL}:8000/api/author > Adiciona um novo autor;
* (PATCH) http://{URL}:8000/api/author > Altera atributos de um autor;
* (DELETE) http://{URL}:8000/api/author/{id} > exclui um autor (soft delete);

### Gerenciamento de categorias (categorias para descriptions, ex.: PHP, Matemática, e etc.):
* (GET) http://{URL}:8000/api/category > Obtém todas as categorias;
* (GET) http://{URL}:8000/api/category/{id} > busca categoria por sua chave primária;
* (GET) http://{URL}:8000/api/category/keyWord/{keyWord} > busca categoria por uma palavra chave que esteja no nome ou em alguma observação;
* (POST) http://{URL}:8000/api/category > Adiciona uma nova categoria;
* (PATCH) http://{URL}:8000/api/category > Altera atributos de uma categoria;
* (DELETE) http://{URL}:8000/api/category/{id} > exclui uma categoria (soft delete);

### Gerenciamento de referências (referências das fontes onde foram buscadas as informações das descriptions.):
* (GET) http://{URL}:8000/api/reference > Obtém todas as referências;
* (GET) http://{URL}:8000/api/reference/{id} > busca referência por sua chave primária;
* (POST) http://{URL}:8000/api/reference > Adiciona uma nova referência;
* (PATCH) http://{URL}:8000/api/reference > Altera atributos de uma referência;
* (DELETE) http://{URL}:8000/api/reference/{id} > exclui uma referência (soft delete);

### Gerenciamento das descrições (Descrição é o recurso onde armazeno a informação principal):
* (GET) http://{URL}:8000/api/description > Obtém todas as descrições;
* (GET) http://{URL}:8000/api/description/{id} > busca descrição por sua chave primária;
* (POST) http://{URL}:8000/api/description > Adiciona uma nova descrição;
* (PATCH) http://{URL}:8000/api/description > Altera atributos de uma descrição;
* (DELETE) http://{URL}:8000/api/description/{id} > exclui uma descrição (soft delete);
* (POST) http://{URL}:8000/api/category/description > Associa uma categoria à uma descrição;