### Introdução

O repositório MinPDO, nele encontramos uma série de funções destinadas a ajudar iniciantes na linguagem PHP na integração de suas aplicações mais rapidamente e de maneira segura, sem ter grande conhecimento de SQL.

### Introduction

The MinPDO repository, it found a number of functions designed to help beginners in PHP language to integrate their applications more rapidly and securely, without having great knowledge of SQL.

***

### Configuração

A configuração inicial é simples, basta abrir o arquivo _minpdo.php_ e na função _conectar()_, alterar as variáveis _$sgbd, $dbhost, $dbname, $dbuser, $dbpass_ para suas credenciais do banco de dados.

### Configuration

The initial setup is simple, just open the main file minpdo.php and function _conectar()_, change the variables _$sgbd, $dbhost, $dbname, $dbuser, $dbpass_ for your database credentials.

***

### Funções

No arquivo php/minpdo.php temos as funções conectar(), atualizar(), consultar(), deletar() e minwhere(). Segue suas definições:

**conectar()**: Não recebe nenhum parâmetro, serve para conectar ao banco de dados;

**atualizar()**: Tem a definição **function atualizar($tabela, $colunas, $valores, $where)**, onde $colunas e _$valores_ podem ser arrays ou não, e_ $where_ tem a possibilidade de receber ou nao ' '(aspas). O objetivo da função é atualizar dados de uma tabela;

**consultar()**: Tem a definição **function consultar($tabela, $coluna = "*", $where = NULL, $ordem = NULL, $limite = NULL, $like = NULL)**, onde o valor _$coluna_ pode receber NULL, '*' ou uma coluna do banco, _$where_ tem a possibilidade de receber ou nao ' '(aspas), _$ordem_ deve receber o nome da coluna e um sinal de + ou - (ASC e DESC, respectivamente), exemplo: 'id-',_$limite_ recebe um valor numérico para adotar um limite da consulta e _$like_ recebe a expreção 'busca', '%busca' ou '%busca%' . O objetivo da função é consultar dados de uma tabela e retornar um array com o resultado;

**inserir()**: Tem a definição **function inserir($tabela, $colunas, $valores)**, onde _$colunas e $valores_ podem ser arrays ou não, serve para inserir dados em uma tabela do banco de dados;

**deletar()**: Tem a definição **function deletar($tabela, $where = NULL)**, onde _$where_ tem a possibilidade de receber ou não ' '(aspas), e caso seja NULL apagará a tabela intera, serve para deletar dados ou uma tabela do banco de dados;

**minwhere()**: Tem a definição **function minwhere($where)**, é uma função interna as anteriores, não deve ser usada diretamente;

### Functions

In php/minpdo.php file functions we conectar(), atualizar(), consultar(), deletar() e minwhere(). Follows your settings:

**conectar()**: You do not receive any parameters, serves to connect to the database;

**atualizar()**: Has the definition **function atualizar($tabela, $colunas, $valores, $where)**, where _$colunas_ and _$valores_ may be arrays or not, and _$where_ has the ability to receive or not '' (quote). The purpose of the function is to update data in a table;

**consultar()**: Has the definition **function consultar($tabela, $coluna = "*", $where = NULL, $ordem = NULL, $limite = NULL, $like = NULL)** where the value _$coluna_ can receive NULL, '*' or a column of the bank, _$where_ have the ability to receive or not '' (quote), _$ordem_ to receive the column name and a + or - sign (ASC and DESC, respectively), ie 'id-' $limite receives a numerical value to adopt a query limit and _$like_ expression like 'search', '% search' or '% search%'. The purpose of the function is to query data from a table and returns an array with the result;

**inserir()**: Has the definition **function inserir($tabela, $colunas, $valores)** of _$colunas_ and _$valores_ may be arrays or not, serves to insert data into a table from the database;

**deletar()**: Has the definition **function deletar($tabela, $where = NULL)**, where _$where_ have the possibility of receiving a '' (quotes), and if NULL delete the interaction table serves to delete data or a database table data;

**minwhere()**: Has the definition **function minwhere($where)** is an internal function of the above should not be used directly;
