TO BE | CASOS DE USO
-- | --
Validar credencias do Funcionário | Validar as credenciais
Obter informações do prontuário do   paciente | Exibir informações do paciente
Inserir informações de exame | Validar dados do paciente
Inserir o paciente no sistema | Registrar paciente
Obter paciente pelo nome | Validar dados do exame
Obter dados de consultas | Registrar exame
Definir equipe | Validar dados do prontuário
Obter quantidade de medicamentos | Registrar prontuário
Exibir informações da consulta | Exibir informações do prontuário
Obter paciente pelo nome | Exibir resultados de exames
  | Validar dados do funcionário
  | Registrar funcionário
  | Validar dados da consulta
  | Registrar consulta
  | Registrar informações do estoque
  | Gerar estatísticas



LISTA DE   CANDIDATAS DO SISTEMA
| --
| Validar as credenciais
| Exibir informações do paciente
| Validar dados do paciente
| Registrar paciente
| Validar dados do exame
| Registrar exame
| Validar dados do prontuário
| Registrar prontuário
| Exibir informações do prontuário
| Exibir resultados de exames
| Validar dados do funcionário
| Registrar funcionário
| Validar dados da consulta
| Registrar consulta
| Registrar informações do estoque
| Gerar estatísticas
| Obter quantidade de medicamentos
| Exibir informações da consulta
| Obter paciente pelo nome



## Agrupamento por Lista de serviços

| **<< Serviço Paciente >>** |
| ---------------- |
| Tipo: Entidade |
| + Exibir informações do paciente |
| + Registrar paciente |
| + Obter paciente pelo nome |

| **<< Serviço Exame >>** |
| ---------------- |
| Tipo: Entidade |
| + Registrar exame |
| + Exibir resultados de exames |

| **<< Serviço Consulta >>** |
| ---------------- |
| Tipo: Entidade |
| + Registrar consulta |
| + Exibir informações da consulta |

| **<< Serviço Prontuário >>** |
| ---------------- |
| Tipo: Entidade |
| + Registrar prontuário |
| + Exibir informações do prontuário |

| **<< Serviço Relatório >>** |
| ---------------- |
| Tipo: Tarefa |
| + Obter quantidade de medicamentos |
| + Gerar estatísticas |

| **<< Serviço Validar >>** |
| ---------------- |
| Tipo: Utilitário |
| + Validar credenciais |
| + Validar dados do exame |
| + Validar dados da consulta |
| + Validar dados do funcionário |
| + Validar dados do paciente |



| Serviço      | Operações a Implementar                |
|--------------|---------------------------------------|
| Paciente     | Implementar operações do zero         |
| Consulta     | Implementar operações do zero         |
| Exame        | Implementar operações do zero         |
| Funcionário  | Implementar operações do zero         |
| Prontuário   | Implementar operações do zero         |
| Utilitários  | Implementar operações do zero         |





### Camada de Lógica de Negócio (Backend):

| Serviço      | Operações                                     |
|--------------|-----------------------------------------------|
| Funcionário  | - Registrar funcionário                       |
| Utilitários  | - Validar as credenciais                      |
|              | - Registrar informações do estoque            |
|              | - Gerar estatísticas                          |
|              | - Obter quantidade de medicamentos            |

### Camada de Dados (Backend):



| Serviço      | Operações a Implementar                |
|--------------|---------------------------------------|
| Paciente     | Implementar operações do zero         |
| Consulta     | Implementar operações do zero         |
| Exame        | Implementar operações do zero         |
| Funcionário  | Implementar operações do zero         |
| Prontuário   | Implementar operações do zero         |
| Utilitários  | Implementar operações do zero         |


### Classificação segundo o Reuso e Granularidade:

- **Reuso:**
  - **Alto Reuso:**
    - Operações comuns a múltiplos serviços, como validação de credenciais e obtenção de quantidade de medicamentos.
  - **Baixo Reuso:**
    - Operações específicas de cada serviço, como registrar paciente, registrar exame, etc.
- **Granularidade:**
  - **Serviços de Baixa Granularidade:**
    - Serviços que realizam operações específicas e bem definidas.
  - **Serviços de Alta Granularidade:**
    - Serviços que abrangem várias operações ou funcionalidades relacionadas.


