# Login com Firebase e OpenID Connect

Este repositório apresenta um exemplo prático e funcional de uma aplicação web com login e cadastro de usuários, utilizando o Firebase para autenticação e o Firestore como banco de dados. O projeto foi desenvolvido com o objetivo de demonstrar como integrar autenticação e autorização com OpenID Connect.

## Tecnologias Utilizadas

Firebase Authentication: Gerencia o processo de autenticação de usuários, com suporte para login e cadastro usando e-mail e senha.
Cloud Firestore: Banco de dados NoSQL usado para armazenar informações adicionais dos usuários, como nome, sobrenome e e-mail.
HTML, CSS e JavaScript: Linguagens utilizadas na construção da interface e da lógica do front-end. O layout é responsivo, com um visual limpo e moderno.

## Funcionalidades Principais

O projeto oferece as seguintes funcionalidades:
Cadastro de Usuário: Permite que novos usuários se cadastrem com nome, sobrenome, e-mail e senha. Caso o e-mail já esteja registrado, uma mensagem de erro é exibida.
Login de Usuário: Usuários já cadastrados podem fazer login com suas credenciais. O ID do usuário autenticado é armazenado no localStorage.
Página Inicial (Homepage): Após o login, o usuário é redirecionado para uma página que exibe seus dados armazenados no Firestore.
Logout: O usuário pode encerrar a sessão, removendo seu ID do localStorage e sendo redirecionado para a tela de login.
Navegação Dinâmica: A interface alterna entre os formulários de login e cadastro de forma fluida, controlada via JavaScript.

## Como Iniciar

Configurar o Firebase: Crie um projeto no console do Firebase e ative o Firebase Authentication (E-mail/Senha) e o Cloud Firestore.
Obter as Chaves de Configuração: Adicione um app web ao projeto Firebase para gerar o objeto de configuração (firebaseConfig).
Atualizar os Arquivos: Substitua os campos de configuração vazios nos arquivos firebaseauth.js e homepage.js com as chaves obtidas.
Executar o Projeto: Abra o arquivo index.html no navegador.

## Estrutura do Projeto

index.html: Página principal com os formulários de login e cadastro.
homepage.html: Página exibida após o login, mostrando os dados do usuário.
firebaseauth.js: Lógica de autenticação e comunicação com o Firestore para login e cadastro.
homepage.js: Verifica o estado de autenticação do usuário e exibe seus dados na homepage.
script.js: Gerencia a alternância entre os formulários de login e cadastro.
style.css: Arquivo de estilos para a interface da aplicação.

## Licença

Este projeto é distribuído sob a Licença Pública Geral GNU v3.0.
