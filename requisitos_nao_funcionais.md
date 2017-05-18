# Requisitos Não Funcionais
 

## 1. Suportabilidade
### 1.1 (RNF001) Navegadores
O sistema deve ser compatível com os seguintes navegadores: Google Chrome, versão 58.0.3029.81 e Mozilla Firefox versão 53.0.2.

## 2. Interfaces com Usuário
### 2.1 (RNF002) Padrão  de interface
O padrão  de interface  adotado foi o padrão do template [Dashgum](http://blacktie.co/2014/07/dashgum-free-dashboard/) , que utiliza-se de componentes do framework [Bootstrap](http://getbootstrap.com/).


## 3. Padrão de Navegação e Leiaute
### 3.1 (RNF003) Padrão  de áreas
O sistema será divido em 3 áreas : menu lateral esquerdo, área principal e topo.
A navegação das telas ficara localizada no menu lateral esquerdo. na área principal ficara todo conteúdo da pagina navegada, na área do topo ficara o botão de sair do sistema.



## 4. Padrões
### 4.1 (RNF004) Padrão  de Internacionalização
Será utilizado o padrão de Internacionalização (**I18n**) na aplicação.

## 5. Consistência das Interfaces com Usuário
### 5.1 (RNF005) Recursos 
O sistema deve utilizar ícones com imagens para facilitar a navegação para usuários principiantes.

## 6. Segurança
### 6.1 (RNF006) Padrão de autenticação.
O sistema deve ter autenticação e autorização através de usuários cadastrado no banco de dados com senhas criptografadas.
O sistema vai utilizar o padrão de autenticação [Spring Security](https://projects.spring.io/spring-security/)

## 7. Testabilidade

### 7.1 (RNF05) Testes com Selenium e JUnit

O sistema deve ter testes funcionais com Selenium com cobertura de todos os fluxos, regras e mensagens e testes Unitários com JUnit com cobertura de 90% do código em todas as camadas.