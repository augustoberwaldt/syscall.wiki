# CdU001 - Gerenciar Operadores

**Resumo**: Esse caso de uso tem por objetivo gerenciar  os operadores do Sistema.Desde a criação
edição e exclusão do usuario no sistema syscall.   
**Tipo**: Concreto

**Atores**:  
 - *Primário*: Administrador  

## Fluxo Principal de Eventos:
P1. O ator se loga no sistema.  
P2. O sistema apresenta tela inicial do sistema [IV001](http://syscall.herokuapp.com/prototypes/index.html).  
P3. O ator seleciona no menu há opção Operadores.     
P4. O sistema mostra  tela de listagem de operadores ([IV002](http://syscall.herokuapp.com/prototypes/usuarios.html)).     
P5. O ator clica no botão de cadastra  ([A1](./CdU001-Gerenciar-Operadores#a1)).        
P6. O ator clica para editar um operador ([A2](./CdU001-Gerenciar-Operadores#a2)).    
P7. O ator clica para  deletar um operador ([A3](./CdU001-Gerenciar-Operadores#a3)).     
P8. O ator  preenche campos de pesquisa e clica em buscar ([A4](./CdU001-Gerenciar-Operadores#a4)). 

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Cadastrar Operador  
A1.1. O sistema mostra formulário de cadastro de operador ([IV003](http://syscall.herokuapp.com/prototypes/usuario_cadastrar.html)).  
A1.2. Ator preenche dados do formulário ([RNG007](./regras_mensagens#rng007)).    
A1.3. Ator clica em salvar .          
A1.4. Sistema retorna mensagem [MSG001](./regras_mensagens#msg001).

<a name="a2"/>    

### A2 Editar Operador 
A1.1. O sistema mostra formulário de cadastro de operador com campos preenchidos ([IV004](http://syscall.herokuapp.com/prototypes/usuario_editar.html)).    
A1.2. Ator altera os  campos do formulário .    
A1.3. Ator clica em salvar.       
A1.4. Sistema retorna mensagem [MSG001](./regras_mensagens#msg001).


<a name="a3"/>    

### A3 Deletar Operador 
A1.1. Ator seleciona operador para excluir.  
A1.2. Ator clica no botão de deletar.  
A1.3. Sistema mostra alerta de confirmação ([MSG004](./regras_mensagens#msg005)).      
A1.4. Ator confirma a  exclusão.    
A1.5. Sistema mostra mensagem de notificação ([MSG005](./regras_mensagens#msg005)).

<a name="a4"/>    

### A4 Buscar Operador na Listagem       
A1.1. Ator seleciona  o filtro.      
A1.2. Ator preenche o filtro.       
A1.3. Ator clica em buscar .       
A1.4. Sistema exibe resultado da busca ([IV005](http://syscall.herokuapp.com/prototypes/usuarios_busca_sem_resultado.html) , [RNG005](./regras_mensagens#rng005)) .
  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Falha na comunicação a o persistir dados no banco de dados.  
E1.1. A qualquer momento após A1 , o sistema pode não salvar o operador  por falha na comunicação com o banco de dados.     
E1.2. O sistema apresenta uma tela com a mensagem ([MSG002](./)).      
E1.3. O fluxo se encerra.      