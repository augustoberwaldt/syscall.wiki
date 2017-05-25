# Especificações de Regras de Negócio e Mensagens do Sistema 

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

### RNG001 - Cadastrar Operador. ([Cdu001](./CdU001-Gerenciar-Operadores))  

O cadastro de operador no sistema só pode ser feito pelo operador Administrador sendo primeiro  administrador cadastrado diretamente no banco de dados.

### RNG002 - Excluir Operador. ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
O único operador que pode deletar um operador e o operador Administrador.
 

### RNG003 - Notificar Operador . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
O operador será notificado que foi criado um cadastro no sistema  e recebera um Email.

### RNG004 - Listagem de Operadores . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
Listagem de operadores deve ser ordenado por Nome de operador.
 
### RNG005 - Filtro de Listagem de Operadores . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
Na listagem de operadores deve haver filtros  pelos campos de Email e Cliente.

### RNG006 - Cadastro de Operadores . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
No formulário de cadastro  o campos clientes de puxar um combo com os clientes cadastrados.

<a name="rng007"/>        

### RNG007 - Cadastro de Operadores . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
No formulário de cadastro  todos campos são obrigatórios.

### RNG008 - Cadastro de Operadores . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
No formulário de cadastro sistema deve validar se o  email informado já existe um operador com o mesmo email.

### RNG009 - Cadastro de Operadores . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
No formulário de cadastro um operador pode pertencer a mais de um cliente.

### RNG010 - Listagem de Operadores . ([Cdu001](./CdU001-Gerenciar-Operadores))  
 
Na listagem de operadores caso retorne mais de 30 resultados, deve ter paginação.

***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

Mensagem a ser apresentada ao usuário (Selecione **Confirmação, Erro, Notificação ou Alerta.**]  
<a name="msg001"/> 
### MSG001:          
Successo. Dados salvos com successo !(**Notificação**)               

<a name="msg002"/>    
                    
### MSG002:                
Erro  a o salvar os dados ! (**Error**)    

<a name="msg003"/>     

### MSG003:  
Nenhum registro encontrado para essa busca (**Alerta**)

<a name="msg004"/>     

### MSG004:       
Tem certeza que deseja excluir esse registro ? (**Confirmação**)    

<a name="msg005"/>   

### MSG005:  
Registro Excluído com sucesso ! (**Notificação**)
