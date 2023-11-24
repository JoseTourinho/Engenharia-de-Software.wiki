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
![sistema](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/49eebf9f-4af0-47dd-96bd-54dc2489e333) <br>
@startuml <br>
title Sistema de Biblioteca <br> 
top to bottom direction <br>
skinparam { <br>
  style strictuml <br>
  packageStyle rect <br>
} <br>
actor Bibliotecário as Librarian <br>
actor Cliente as User1 <br>
(Pegar Livro) --> Librarian : Consultar Bibliotecário <br> 
(Menu) --> (Pegar Livro) : Procurar Estante <br> 
User1 --> (Menu) : Observar Menu <br> 
User1 --> Librarian : Realizar Devolução <br> 
User1 --> Librarian : Solicitar Renovação <br>

rectangle "Balcão de atendimento" { <br>
  actor Bibliotecário as Librarian <br>
  Librarian -- (Consultar Ficha do Cliente) <br>
  (Consultar Ficha do Cliente) -- (Marcar na Ficha) <br>
  (Marcar na Ficha) -- (Verificar Prazo) <br>
  (Verificar Prazo) -- (Devolução do Livro) <br>
  (Verificar Prazo) -- (Renovação do Livro) <br>
} <br>
@enduml <br>
### 2.2.2.2 Modelagem com o diagrama de Atividades UML do Caso de Uso

Caso de Uso: Solicitar a alocação de um livro <br>
Atores: Cliente <br>
Propósito: Pegar um livro emprestado ou realizar a devolução dele. <br>
Descrição: O Cliente chega ao balcão de atendimento e solicita a verificação de seu cadastro e a devolução, pegar emprestado ou comprar o livro. <br>
Tipo: Primário, essencial. <br>
Referência (as funções básicas): R1.3, R1.4, R1.6 <br>
![imagem_2023-11-24_155204519](https://github.com/JoseTourinho/Engenharia-de-Software/assets/147114221/a7d2cef7-ac75-4928-988b-a4ab7b2188a7)<br>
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

