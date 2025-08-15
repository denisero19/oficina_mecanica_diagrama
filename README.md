# Sistema de Oficina Mecânica 👨‍🔧

Este projeto representa o **Modelo Lógico e Físico** de um sistema para gerenciamento de uma **Oficina Mecânica**, implementado em **MySQL**.  
O diagrama foi criado no **MySQL Workbench** e contém todas as entidades, atributos e relacionamentos necessários para o controle de clientes, automóveis, ordens de serviço, mecânicos, peças, serviços e revisões periódicas.

---

## 📋 **Descrição Geral**

O sistema gerencia:
- **Clientes** e seus **Automóveis**;
- **Ordens de Serviço** vinculadas a **Serviços**, **Peças** e **Pagamentos**;
- **Equipes de Mecânicos** responsáveis por **Consertos** e **Revisões Periódicas**.

O modelo segue o padrão **DER (Diagrama Entidade-Relacionamento)** com chaves primárias (PK), estrangeiras (FK) e relacionamentos adequados para integridade referencial.

---

## 🛠️ **Entidades Principais**
1. **Cliente** — Cadastro de clientes da oficina.
2. **Automóvel** — Informações dos veículos dos clientes.
3. **Ordem de Serviço** — Controle das ordens com detalhes de serviços, peças e valores.
4. **Serviço** — Tipos de serviços prestados.
5. **Item OS** — Serviços específicos associados a uma OS.
6. **Peça** — Peças utilizadas nos serviços.
7. **Item Peça** — Registro das peças utilizadas em uma OS.
8. **Mecânico** — Cadastro de mecânicos.
9. **Equipe de Mecânicos** — Grupos de mecânicos para execução de serviços.
10. **Revisão Periódica** — Histórico e agendamentos de revisões.
11. **Conserto** — Serviços de reparo realizados.

---

## 🗄️ **Diagrama**
O diagrama foi construído no **MySQL Workbench** e está representado visualmente da seguinte forma:

<img src="./imagem/Oficina Mecanica.png">

---

## 💾 **Script SQL**

```sql
CREATE DATABASE OficinaMecanica;
USE OficinaMecanica;

-- Tabela Cliente
CREATE TABLE Cliente (
    idCliente INT PRIMARY KEY,
    Nome VARCHAR(45),
    CPF VARCHAR(45),
    Endereco VARCHAR(45),
    Automovel_idAutomovel INT
);

-- Tabela Automóvel
CREATE TABLE Automovel (
    idAutomovel INT PRIMARY KEY,
    Marca VARCHAR(45),
    Modelo VARCHAR(45),
    Ano VARCHAR(45),
    Placa VARCHAR(45)
);

-- Tabela Serviço
CREATE TABLE Servico (
    idServico INT PRIMARY KEY,
    descricao VARCHAR(45),
    preco FLOAT
);

-- Tabela Item OS (Serviços na Ordem de Serviço)
CREATE TABLE Item_OS (
    Ordem_de_Servico_idOrdem_de_Servico INT,
    Servico_idServico INT,
    PRIMARY KEY (Ordem_de_Servico_idOrdem_de_Servico, Servico_idServico)
);

-- Tabela Ordem de Serviço
CREATE TABLE Ordem_de_Servico (
    idOrdem_de_Servico INT PRIMARY KEY,
    data_emissao DATE,
    valor_total FLOAT,
    Cliente_idCliente INT,
    Automovel_idAutomovel INT
);

-- Tabela Peça
CREATE TABLE Peca (
    idPeca INT PRIMARY KEY,
    nome VARCHAR(45),
    valor_unitario FLOAT
);

-- Tabela Item Peça
CREATE TABLE Item_Peca (
    Ordem_de_Servico_idOrdem_de_Servico INT,
    Peca_idPeca INT,
    quantidade INT,
    PRIMARY KEY (Ordem_de_Servico_idOrdem_de_Servico, Peca_idPeca)
);

-- Tabela Mecânico
CREATE TABLE Mecanico (
    idMecanico INT PRIMARY KEY,
    Nome VARCHAR(45),
    Especialidade VARCHAR(45),
    Endereco VARCHAR(45)
);

-- Tabela Equipe de Mecânicos
CREATE TABLE Equipe_de_mecanicos (
    idEquipe_de_mecanicos INT PRIMARY KEY,
    Nome VARCHAR(45),
    Mecanico_idMecanico INT
);

-- Tabela Revisão Periódica
CREATE TABLE Revisao_periodica (
    idRevisao_periodica INT PRIMARY KEY,
    data DATE,
    Equipe_de_mecanicos_idEquipe_de_mecanicos INT
);

-- Tabela Conserto
CREATE TABLE Conserto (
    idConserto INT PRIMARY KEY,
    data DATE,
    Equipe_de_mecanicos_idEquipe_de_mecanicos INT
);

-- Relacionamentos (Foreign Keys)
ALTER TABLE Cliente 
ADD CONSTRAINT fk_cliente_automovel 
FOREIGN KEY (Automovel_idAutomovel) REFERENCES Automovel(idAutomovel);

ALTER TABLE Ordem_de_Servico
ADD CONSTRAINT fk_ordem_cliente 
FOREIGN KEY (Cliente_idCliente) REFERENCES Cliente(idCliente),
ADD CONSTRAINT fk_ordem_automovel 
FOREIGN KEY (Automovel_idAutomovel) REFERENCES Automovel(idAutomovel);

ALTER TABLE Item_OS
ADD CONSTRAINT fk_itemos_ordem 
FOREIGN KEY (Ordem_de_Servico_idOrdem_de_Servico) REFERENCES Ordem_de_Servico(idOrdem_de_Servico),
ADD CONSTRAINT fk_itemos_servico 
FOREIGN KEY (Servico_idServico) REFERENCES Servico(idServico);

ALTER TABLE Item_Peca
ADD CONSTRAINT fk_itempeca_ordem 
FOREIGN KEY (Ordem_de_Servico_idOrdem_de_Servico) REFERENCES Ordem_de_Servico(idOrdem_de_Servico),
ADD CONSTRAINT fk_itempeca_peca 
FOREIGN KEY (Peca_idPeca) REFERENCES Peca(idPeca);

ALTER TABLE Equipe_de_mecanicos
ADD CONSTRAINT fk_equipe_mecanico 
FOREIGN KEY (Mecanico_idMecanico) REFERENCES Mecanico(idMecanico);

ALTER TABLE Revisao_periodica
ADD CONSTRAINT fk_revisao_equipe 
FOREIGN KEY (Equipe_de_mecanicos_idEquipe_de_mecanicos) REFERENCES Equipe_de_mecanicos(idEquipe_de_mecanicos);

ALTER TABLE Conserto
ADD CONSTRAINT fk_conserto_equipe 
FOREIGN KEY (Equipe_de_mecanicos_idEquipe_de_mecanicos) REFERENCES Equipe_de_mecanicos(idEquipe_de_mecanicos);
