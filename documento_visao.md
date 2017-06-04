# Documento de Visão  
  
## 1. Objetivo  
_O propósito deste documento é coletar, analisar e definir as necessidades de alto-nível e características do sistema, focando nas potencialidades requeridas pelos afetados e usuários-alvo, e como estes requisitos foram abordados no sistema.
A visão do sistema documenta o ambiente geral de processos desenvolvidos para o sistema, fornecendo a todos os envolvidos uma descrição compreensível deste e suas macro-funcionalidades.
O Documento de Visão documenta as necessidades e funcionalidades do sistema_

## 2. Descrição do Problema  
- O problema de gerenciar os Atendimentos (chamados) da empresa.
- Afeta os colaboradores da empresa, e seu impacto é a dificuldade em gerenciar os chamados abertos pelos clientes da empresa.  
- Uma solução de sucesso seria uma aplicação que  gerencia-se todo processo de atendimento de um chamado, ajudando os colaboradores da empresa a realizar um melhor controle dos atendimento junto aos clientes.

## 3. Definição das Partes Interessadas  

### Cliente  
 1. **Nome**: Moovin Plataforma de E-commerce .   
   - **Descrição**: Empresa com foco em desenvolvimento de plataforma de e-commerce   
   - **Responsabilidades**:  Alexandre Sordi será responsável por fornecer as informações necessárias para o desenvolvimento da solução , bem como acompanhar o desenvolvimento da solução proposta por esse documento. Gestor de Projeto Paulo Henrique vai acompanhar os requisito solicitados
 

### Time de Desenvolvimento

 1. **Nome**: Augusto Berwaldt.
   - **Descrição**: Aluno do curso de Analise e Desenvolvimento de Sistema do IFRS campus canoas.  
   - **Responsabilidades**: Responsável por realizar a analise e o desenvolvimento do sistema.

## 4. Descrição do Produto  

 - Para os colaboradores da empresa Moovin Plataforma E-commerce  
 Que necessitam de um produto que gerencie os atendimentos dos clientes da empresa, para melhorar atender seus clientes
 dando maior agilidade no processo de atendimento da empresa. 
 - O Sistema de Chamados  (Syscall)  
 - É um sistema de informação de gestão atendimentos
 -  Que tem como principal benefício oferecer recursos para gerenciar os atendimentos abertos pelos clientes ; 
 - Ao contrário de outros softwares, como  Acelerato ou Tomticket, o sistema visa  um sistema com foco no processo de gerecimento de chamados, diferente dos concorrentes que abrangem outros processo junto com o  processo de chamado.   

## 5. Necessidades e Funcionalidades do Produto  

### 1. Gerenciar Chamados.
 - **Benefício**: Importante
 - **Funcionalidades**:  
    1. Cadastrar chamados no sistema, uma chamado seria  uma demanda que o cliente da empresa abre esse chamado pode ser do tipo erro ou melhoria.
       - Atores : Operadores  
    2. Editar chamados  o sistema deve permitir ser editado um chamado aberto pelo um operador da empresa ou da empresa que criou ele.
       - Atores : Operadores  
    3. Visualizar chamados 
       - Atores : Operadores
  
### 2. Gerenciar Clientes.
 - **Benefício**: Importante
 - **Funcionalidades**:  
    1. Cadastrar clientes no sistema.
       - Atores : Operadores  
    2. Editar clientes  o sistema deve permitir editar cliente já cadastrados.
       - Atores : Operadores  
    3. Visualizar Clientes
       - Atores : Operadores

### 3. Gerenciar Operadores.
 - **Benefício**: Importante
 - **Funcionalidades**:  
    1. Cadastrar operadores no sistema.
       - Atores : Administrador  
    2. Editar operadores o sistema deve permitir editar operadores já cadastrados.
       - Atores : Administrador  
    3. Visualizar operadores
       - Atores : Administrador  

## 6. Proposta de Solução Tecnológica Escolhida  
### Hardware
Computador desktop ou notebook com:

Processador: Core i3 2.30 Ghz ou superior   
Tela de 14" ou acima com resolução a partir de 1024 x 768   
Memória RAM de 4GB   
HD a partir de 500GB   
Placa de vídeo integrada    
Placa de rede / wireless;    

### Software
 - Linguagem de Programação Java versão 1.8 
 - Framework de desenvolvimento [Spring boot](https://projects.spring.io/spring-boot/)   
 - Linguagem de Marcação [HTML](https://pt.wikipedia.org/wiki/HTML) e [XML](https://pt.wikipedia.org/wiki/XML)   
 - Linguagem de Programação [javascript](https://pt.wikipedia.org/wiki/JavaScript)   
 - Folhas de estilos [Css](https://pt.wikipedia.org/wiki/Cascading_Style_Sheets)   
 - Um repositório de arquivos no [Github](https://github.com/)   
 - Provedor de aplicação em nuvem [Heroku](https://www.heroku.com/)
 - Framework de Testes  [fluentlenium](http://fluentlenium.org/)
 - Gerenciador de dependências [Maven](https://maven.apache.org/)
 - Ferramenta de gerenciamento de versionamento  [Git](https://git-scm.com/)      
 - Banco de dados de desenvolvimento [H2](http://www.h2database.com)    
- [IDE](https://pt.wikipedia.org/wiki/Ambiente_de_desenvolvimento_integrado) de desenvolvimento [IntelliJ IDEA](https://www.jetbrains.com/idea/) ou [STS](https://spring.io/tools)   

## 7. Restrições  
 
**Funcionais/Negócio** 

 - O sistema não deve permitir que outros operadores visualizem seus dados, ou alterem eles.
 - O sistema não deve permitir mais que 5 tentativas  de login com erro de autenticação.

**Tecnológicas**      
- Sistema será suportado pelos navegadores Firefox, Chrome e Internet Explorer 8.
- Sistema será adaptável diferentes tipos de resolução.

**Operacionais**

 - O sistema deve realizar a criação do banco de dados no momento do build da aplicação no servidor de desenvolvimento.   
 - Banco  de dados da aplicação já deve estar criado no ambiente de produção.



