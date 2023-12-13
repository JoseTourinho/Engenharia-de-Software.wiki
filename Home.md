<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td>
<![unochapeco](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/1c53fcd2-1779-43ae-a081-1594c194fd48)
width="70"
height="85" />
</td>
</tr>
</tbody>

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ
# ESCOLA POLITÉCNICA

# Título: _**"SISTEMA DE ALOCAÇÃO DE LIVROS - SALS"**_
## Aluno Da Universidade Comunitária da Região de Chapecó:
**Aluno. José Henrique Tourinho de Carvalho**

### Chapecó, 18 de outubro de 2023.

***

# 1. Introdução
## 1.1 Resumo do Projeto
**1.1.1 Descrição Textual.**
SISTEMA DE ALOCAÇÃO DE LIVROS - SALS: <br>
O sistema começa de uma biblioteca, onde o usuário busca em uma biblioteca um livro específico, e portanto irá observar o “menu” falando o gênero de cada estante na biblioteca.
Então o cliente pega o livro que ele quiser e leva para o balcão, onde o livro e a data de devolução do livro é marcado na ficha do cliente, então quando o prazo de devolução chegar ele deve retornar o livro ou fazer a renovação do mesmo. <br>
**1.1.2 Características gerais do "Sistema de Alocação de Livros - SALS":** <br>
O sistema ira procurar uma forma de padronizar e auxiliar novos funcionários, assim como reforçar os padrões de atendimento, além de prover informações necessárias para o cliente, um dos seus principais objetivos é visar a simplificação até mesmo para aqueles que não tem muito conhecimento em tecnologia em geral. <br>
## 1.2 Plataforma de desenvolvimento (O equipamento dos desenvolvedores e ferramentas de software). <br>
Hardware Necessário: Um computador com capacidade mínima de 8 GB de RAM, 128GB de SSD, I3, com Acesso a Internet. <br>

O sistema irá ter um programa de cadastro para todos os cliente, contendo um histórico de cada livro e devolução feito pelo cliente no passado, assim como no futuro.
## 1.3 Plataforma de operação (O equipamento do cliente/usuário do sistema)
O SALS visa ser usado em pelos clientes e pelos funcionários, contendo informações o suficiente para funcionários conseguirem ter mais tempo sobrando para outras atividades, já que ele visa a simplificação do atendimento ao cliente. <br>
Operação em Computadores:
Hardware: Processador Intel Core i5, 8 GB de RAM, disco rígido de 128 GB. Sistema Operacional: Windows 10, macOSX, Ubuntu Linux. Navegador Web: Google Chrome, Mozilla Firefox, Microsoft Edge, Opera. Banco de Dados: MySQL.
## 1.5 Perspectiva do produto
### 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)
Modo de operação baseado em interface gráfica de usuário (GUI): o sistema é acessado por meio de uma interface gráfica interativa, como botões, menus e janelas. Exemplo: selecionar itens do menu, fazer pedidos e visualizar o status do pedido.<br>
Modo de operação baseado em navegador web: o sistema é acessado por meio de um navegador web em um dispositivo conectado à internet. Exemplos: O sistema tem um baco de dados onde os funcionários podem criar novos cadastros e editar os existentes
## 1.6 Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)
No geral, o que o sistema deve fazer: <br>
* R1.0 Cadastrar novos clientes. <br>
* R1.1 Editar clientes já cadastrados. <br>
* R1.2 Histórico de antigas alocações de livros. <br>
* R1.3 Que livros estão disponíveis para locação. <br>
* R1.4 Uma área de faturas, onde se pode ver as faturas em aberto e com baixa dos clientes. <br>
* R1.5 Impossibilitar a alocação se tiver faturas em aberto <br>
* R1.6 Simplificar o atendimento ao cliente <br>
## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino-médio, graduação, especialista, engenheiro, doutor, etc...)
<table style="border-collapse: collapse; width: 100%; color: #000080;">
<thead style="width: 25%; border: 2px solid black;">
<th style="width: 25%; border: 2px solid black;">
Usuários
</th>
<th style="width: 25%; border: 2px solid black;">
Descrição
</th>
</thead>
<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td style="width: 25%; border: 2px solid black;">
Clientes
</td>
<td style="width: 25%; border: 2px solid black;">
Os cliente terão acesso somente ao seu cadastro, fazendo com que eles somente tenham acesso ao site, assim eles tem acesso a suas faturas e conseguem conferir livros disponíveis e suas entregas de devoluções. Eles podem acessar o sistema quando eles quiserem, requisitando somente o básico de conhecimento em tecnologia.
</td>
</tr>
<tr>
<td style="width: 25%; border: 2px solid black;">
Atendente
</td>
<td style="width: 25%; border: 2px solid black;">
Os atendentes tem acesso a criação, edição e exclusão de cadastros no sistema, assim como a possibilidade de editar os livros disponíveis e não disponíveis e também podem acessar os cadastros dos cliente e conferir faturas, etc.
</td>
</tr>
</tbody>
</table> <br>


## 2.2 Requisitos funcionais <br>
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
![imagem_2023-11-24_155436237](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/803732bf-b3f3-4464-8945-00e570f6a748) <br>
@startuml<br>
!theme cloudscape-design<br>
skinparam actorStyle awesome<br>
top to bottom direction<br>
!define BACKGROUND_COLOR white<br>
skinparam backgroundColor BACKGROUND_COLOR<br>

actor Bibliotecário as Bibli<br>
actor Cliente as Cli<br>

package "SISTEMA DE ALOCAÇÃO DE LIVROS - SALS" as Sistema #white;line:black;line.bold;text:black; {<br>
   usecase "Verificar Prazo" as Pra<br>
    usecase "Procurar Estante" as Proc<br>
    usecase "Observar Menu" as Obser<br>
    usecase "Verificar disponibilidade do livro" as Verif<br>
    usecase "Marcar na Ficha" as Ficha<br>
    usecase "Fazer a devolução"as Devo<br>
    usecase "Fazer a Renovação" as Reno<br>
    usecase "Pegar Livro" as Pegar<br>
    usecase "Procurar Outro Livro" as Procu<br>
    usecase "Desistir da alocação" as Desis<br>
    usecase "Cadastrar o Cliente no Sistema" as Cadas<br>
    Procu .. Obser #line:red;text:blue : <include><br>
    Verif --> Cadas #yellow;line:yellow;line.bold;text:blue<br>
    Cadas .. Ficha #line:red;text:blue : <include><br>
    Verif .. Procu #line:red;text:blue : <extend><br>
    Proc .. Obser #line:red;text:blue : <include><br>
    Obser .. Pegar #line:red;text:blue : <include><br>
    Verif .. Ficha #line:red;text:blue : <include><br>
    Verif .. Desis #line:red;text:blue : <extend><br>
    Ficha --> Pra #yellow;line:yellow;line.bold;text:blue<br>
    Pra --> Devo #yellow;line:yellow;line.bold;text:blue<br>
    Devo --> Reno #yellow;line:yellow;line.bold;text:blue<br>
    Pegar .. Verif #line:red;text:blue : <include><br>
}<br>

Cli -left- Proc #blue;line:blue;line.bold;text:blue<br>
Cli -- Obser #blue;line:blue;line.bold;text:blue<br>
Cli -- Verif #blue;line:blue;line.bold;text:blue<br>
Cli -- Ficha #blue;line:blue;line.bold;text:blue<br>
Bibli -right- Cadas #blue;line:blue;line.bold;text:blue<br>
Bibli -right- Ficha #blue;line:blue;line.bold;text:blue<br>
Bibli -right- Verif #blue;line:blue;line.bold;text:blue<br>
Bibli -right- Devo #blue;line:blue;line.bold;text:blue<br>
Bibli -right- Reno #blue;line:blue;line.bold;text:blue<br>
Bibli -right- Pra #blue;line:blue;line.bold;text:blue<br>
@enduml

### 2.2.3.1 Caso de Uso Expandido "Verificar disponibilidade do livro" <br>

Caso de Uso: Verificar Disponibilidade do livro <br>
Atores: Cliente <br>
Propósito: Verificar se o livro escolhido está disponível para a alocação. <br>
Descrição: O Cliente chega ao balcão de atendimento e solicita a verificação do livro. <br>
Tipo: Primário, essencial. <br>
Referência (as funções básicas): R1.3, R1.4, R1.6 <br>

Sequencia Típica de Eventos: <br>
</th>
</thead>
<table style="border-collapse: collapse; width: 100%; color: #000080;"> 
<thead style="width: 25%; border: 2px solid black;">
<th style="width: 25%; border: 2px solid black;">
Ação do Ator
</th>
<th style="width: 25%; border: 2px solid black;">

Resposta do Sistema
</th>
</thead>
<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td style="width: 25%; border: 2px solid black;">
1 - Cliente leva livro ao Balcão
</td>
<td style="width: 25%; border: 2px solid black;">
2 - Atendente verifica se livro está disínivel
</td>
</tr>
<tr>
<td style="width: 25%; border: 2px solid black;">
3 - Cliente pega o livro
</td>
<td style="width: 25%; border: 2px solid black;">
4 - Atendente marca na ficha do cliente 
</td>
</tr>
<tr>

<td colspan="2" class="bold-title">
</tbody>
</table>
 <br>

### 2.2.3.2 Caso de uso Expandido "Verificar Prazo" <br>
Caso de Uso: Verificar Prazo <br>
Atores: Cliente <br>
Propósito: Verificar se o prazo do livro locado está chegando. <br>
Descrição: O Cliente chega ao balcão de atendimento e solicita a verificação do prazo. <br>
Tipo: Primário, essencial. <br>
Referência (as funções básicas): R1.3, R1.4, R1.6 <br>
Sequencia Típica de Eventos: <br>
</th>
</thead>
<table style="border-collapse: collapse; width: 100%; color: #000080;"> 
<thead style="width: 25%; border: 2px solid black;">
<th style="width: 25%; border: 2px solid black;">
Ação do Ator
</th>
<th style="width: 25%; border: 2px solid black;">

Resposta do Sistema
</th>
</thead>
<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td style="width: 25%; border: 2px solid black;">
1 - Cliente leva livro ao Balcão
</td>
<td style="width: 25%; border: 2px solid black;">
2 - Atendente verifica se o prazo do livro
</td>
</tr>
<tr>
<td style="width: 25%; border: 2px solid black;">
3 - Cliente devolve o livro
</td>
<td style="width: 25%; border: 2px solid black;">
4 - Atendente marca na ficha do cliente 
</td>
</tr>
<tr>
 </tbody>
</table>
<br>

### 2.2.3.3 Caso de uso Expandido "Cadastrar o Cliente no Sistema" <br>
Caso de Uso: Cadastrar o Cliente no Sistema <br>
Atores: Bibliotecário<br>
Propósito: Colher os dados do e cadastrar o cliente no sistema. <br>
Descrição: O bibliotecário informa que para ter uma ficha precisa ter um cadastro, por isso é papel do bibliotecário coletar os dados e cadastrar o cliente. <br>
Tipo: Primário, essencial. <br>
Referência (as funções básicas): R1.3, R1.4, R1.6 <br>
Sequencia Típica de Eventos: <br>

</th>
</thead>
<table style="border-collapse: collapse; width: 100%; color: #000080;"> 
<thead style="width: 25%; border: 2px solid black;">
<th style="width: 25%; border: 2px solid black;">
Ação do Ator
</th>
<th style="width: 25%; border: 2px solid black;">

Resposta do Sistema
</th>
</thead>
<tbody style="width: 25%; border: 2px solid black;">
<tr>
<td style="width: 25%; border: 2px solid black;">
1 - bibliotecário solicita os dados do cliente
</td>
<td style="width: 25%; border: 2px solid black;">
2 - Bibliotecário informa os dados ao sistema
</td>
</tr>
<tr>
<td style="width: 25%; border: 2px solid black;">
3 - Cadastro concluido!
</td>
<td style="width: 25%; border: 2px solid black;">
-  
</td>
</tr>
<tr>
 </tbody>
</table>
<br>

### 2.2.4.1 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido: "Verificar disponibilidade do livro", Item 2.2.3.1: <br>
![imagem_2023-11-24_160559671](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/2cb18a75-b310-4328-9117-6b2f3d13ed1d) <br>
@startuml<br>
start<br>
:Cliente leva o livro ao balcão;<br>
:Atendente verifica se o livro está dísponivel;<br>
if (Livro está disponivel?) then (sim)<br>
:Cliente pega o livro;<br>
:Atendente Marca na ficha do cliente;<br>
stop<br>
else (não)<br>
if (Cliente quer pegar outro Livro?) then (sim)<br>
: Cliente volta a estante;<br>
stop<br>
else (não)<br>
: cliente desiste da locação;<br>
stop<br>
endif<br>
endif<br>
@enduml<br>

### 2.2.4.2 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido: "Verificar disponibilidade do livro", Item 2.2.3.2: <br>
![imagem_2023-11-24_165115405](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/f5e783b8-26aa-48a3-b790-9fd23fbe79a0) <br>
@startuml<br>
start<br>
:Cliente Chega ao balcão com o livro;<br>
:Atendente verifica o prazo do livro;<br>
if (Está chegando o prazo?) then (sim)<br>
fork<br>
  :Cliente devolve o livro;<br>
fork again<br>
  :Cliente renova o prazo do livro;<br>
end fork<br>

:Atendente Marca na ficha do cliente;<br>
stop<br>
else (não)<br>
if (Cliente quer pegar outro Livro?) then (sim)<br>
: Cliente volta a estante;<br>
stop<br>
else (não)<br>
: cliente desiste da locação;<br>
stop<br>
endif<br>
@endif<br>
@enduml<br>

### 2.2.4.3 Modelagem com o diagrama de Atividades UML do Caso de Uso expandido: "Verificar disponibilidade do livro", Item 2.2.3.3:
![imagem_2023-11-24_170138969](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/ec34b8bb-6ad9-4f26-ab60-bc6ecc94df0e)<br>
@startuml<br>
start<br>
:Bibliotecário solicita os dados para realizar o cadastro;<br>
:Cliente fornece os dados;<br>
:Bibliotecário informa e cadastra o cliente no sistema;<br>
stop<br>
@enduml<br>

## 2.4 Objetos/Classes

### 2.4.1 Modelo Conceitual/Classes de Análise/Modelo de Domínio (Classes,Associações, nomes das associações, Multiplicidades e Atributos)

![Captura de tela 2023-12-06 204013](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/d874880a-d34d-4e56-b0dc-6ff3d63cbb37)

# 3. Análise de UCP
https://docs.google.com/spreadsheets/d/1fUsBq233H-x6uxnTKaKmBMXc1f4o_yW1A-XVRJPNSNs/edit#gid=1799302110<br>




