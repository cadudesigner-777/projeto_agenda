PROJETO AGENDA DE CONTATOS

DESCRIÇÃO DO PROJETO
Este projeto consiste em um sistema de agenda de contatos desenvolvido em PHP
com banco de dados MySQL. O sistema permite cadastrar, visualizar, editar e
excluir contatos, além de exibir mensagens de sucesso utilizando sessões.

REQUISITOS PARA EXECUÇÃO
- Servidor local (XAMPP, WAMP ou Laragon)
- PHP versão 7.4 ou superior
- MySQL
- Navegador web

PASSO A PASSO PARA EXECUTAR
1. Instalar um servidor local (ex: XAMPP)
2. Colocar a pasta do projeto dentro da pasta htdocs
3. Iniciar Apache e MySQL
4. Criar o banco de dados no phpMyAdmin
5. Configurar o arquivo connection.php
6. Acessar o projeto pelo navegador

BANCO DE DADOS
Nome do banco: agenda

TABELA: contatos
- id: INT (chave primária, auto incremento)
- nome: VARCHAR(150)
- telefone: VARCHAR(20)
- observacao: TEXT
