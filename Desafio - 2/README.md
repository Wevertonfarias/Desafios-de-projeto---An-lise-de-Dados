### 🔧 Projeto de Banco de Dados – Oficina Mecânica

Este repositório contém os modelos conceitual e lógico de um banco de dados para um sistema de controle e gerenciamento de ordens de serviço em uma oficina mecânica.

#### 📝 Descrição
O projeto foi desenvolvido para atender às necessidades de uma oficina que gerencia:
- Clientes e seus veículos
- Emissão e execução de ordens de serviço (OS)
- Equipes e mecânicos responsáveis
- Serviços de mão de obra e peças utilizadas em cada OS

O modelo permite acompanhar desde a entrada do veículo, aprovação dos serviços e peças, até a conclusão e o cálculo do valor total de cada ordem.

#### 🎯 Objetivos do Projeto
Criar um esquema conceitual e lógico que contemple:
- **Clientes e Veículos** – Um cliente pode possuir vários veículos, e cada veículo pode ter múltiplas ordens de serviço.  
- **Ordem de Serviço (OS)** – Registro com número, datas de emissão e conclusão prevista, status e valor total.  
- **Equipes e Mecânicos** – Cada OS é atribuída a uma equipe, e cada equipe pode ser formada por vários mecânicos, com registro de especialidade.  
- **Serviços e Peças** – Controle detalhado de serviços (mão de obra) e peças, incluindo quantidade e valores efetivos aplicados na OS.

#### 📊 Modelo Conceitual
Abaixo está o diagrama conceitual da oficina mecânica:

![Modelo Conceitual](oficina.png)


#### 🗃️ Modelo Lógico
Abaixo está o diagrama lógico do banco de dados:
![Modelo Lógico](oficinaMecânica.png) 

#### 🛠️ Tecnologias
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)

#### 👤 Autor
**Weverton Farias**  
[LinkedIn](https://www.linkedin.com/) | [GitHub](https://github.com/))