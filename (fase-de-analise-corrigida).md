

#### TO BE | Casos de Uso
**TO BE** | **Casos de Uso**
-- | --
Validar credenciais do Funcionário | Validar as credenciais
Obter informações do prontuário do paciente | Exibir informações do prontuário
Inserir informações de exame | Registrar exame
Inserir o paciente no sistema | Registrar paciente
Obter paciente pelo nome | Obter paciente pelo nome
Obter dados de consultas | Exibir informações da consulta
Definir equipe | Registrar equipe
Obter quantidade de medicamentos | Obter quantidade de medicamentos
Exibir informações da consulta | Exibir informações da consulta
Obter paciente pelo nome | Obter paciente pelo nome
 | Validar dados do funcionário
 | Registrar funcionário
 | Validar dados da consulta
 | Registrar consulta
 | Registrar informações do estoque
 | Gerar estatísticas

#### Lista de Candidatos do Sistema
**Serviços Identificados**
- Validar as credenciais
- Exibir informações do prontuário
- Registrar exame
- Registrar paciente
- Obter paciente pelo nome
- Exibir informações da consulta
- Registrar equipe
- Obter quantidade de medicamentos
- Validar dados do funcionário
- Registrar funcionário
- Validar dados da consulta
- Registrar consulta
- Registrar informações do estoque
- Gerar estatísticas

### Agrupamento por Lista de Serviços
**<< Serviço Paciente >>**
- Tipo: Entidade
- Operações:
  - Registrar paciente
  - Obter paciente pelo nome

**<< Serviço Exame >>**
- Tipo: Entidade
- Operações:
  - Registrar exame
  - Exibir resultados de exames

**<< Serviço Consulta >>**
- Tipo: Entidade
- Operações:
  - Registrar consulta
  - Exibir informações da consulta

**<< Serviço Prontuário >>**
- Tipo: Entidade
- Operações:
  - Registrar prontuário
  - Exibir informações do prontuário

**<< Serviço Funcionário >>**
- Tipo: Entidade
- Operações:
  - Registrar funcionário
  - Validar dados do funcionário

**<< Serviço Relatório >>**
- Tipo: Tarefa
- Operações:
  - Obter quantidade de medicamentos
  - Gerar estatísticas

**<< Serviço Validação >>**
- Tipo: Utilitário
- Operações:
  - Validar dados do paciente
  - Validar dados do exame
  - Validar dados do prontuário
  - Validar dados da consulta
  - Validar dados do funcionário

### Classificação dos Serviços por Camadas
**Serviço** | **Operações a Implementar** | **Camada**
-- | -- | --
Paciente | Registrar paciente, Obter paciente pelo nome | Entidade
Consulta | Registrar consulta, Exibir informações da consulta | Entidade
Exame | Registrar exame, Exibir resultados de exames | Entidade
Funcionário | Registrar funcionário, Validar dados do funcionário | Entidade
Prontuário | Registrar prontuário, Exibir informações do prontuário | Entidade
Relatório | Obter quantidade de medicamentos, Gerar estatísticas | Tarefa
Validação | Validar dados do paciente, Validar dados do exame, Validar dados do prontuário, Validar dados da consulta, Validar dados do funcionário | Utilitário

