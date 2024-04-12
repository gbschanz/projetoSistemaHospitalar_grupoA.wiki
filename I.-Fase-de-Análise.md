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
| Exibir informações do   prontuário
| Exibir resultados de exames
| Validar dados do funcionário
| Registrar funcionário
| Validar dados da consulta
| Registrar consulta
| Registrar informações do   estoque
| Gerar estatísticas
| Obter quantidade de   medicamentos
| Exibir informações da consulta
| Obter paciente pelo nome



## Agrupamento por Lista de serviços


| Serviços       | Operaçôes                     |
|----------------|----------------------------------|
| Paciente       | Exibir informações do paciente   |
| Paciente       | Registrar paciente               |
| Paciente       | Obter paciente pelo nome        |
| Exame          | Registrar exame                  |
| Exame          | Exibir resultados de exames      |
| Prontuário     | Registrar prontuário            |
| Prontuário     | Exibir informações do prontuário|
| Funcionário    | Registrar funcionário           |
| Consulta       | Registrar consulta               |
| Consulta       | Exibir informações da consulta   |
| Utilitários    | Validar as credenciais           |
| Utilitários    | Registrar informações do estoque |
| Utilitários    | Gerar estatísticas               |
| Utilitários    | Obter quantidade de medicamentos |



## Análise de gaps utilizando tabelas:

| Operação Candidata         | Serviço Candidato | Cenários de Reuso                                             |
|----------------------------|-------------------|---------------------------------------------------------------|
| Exibir informações do paciente | Paciente          | - Se houver um sistema de gestão de pacientes (EHR/EMR) já implementado na instituição, pode-se reutilizar sua funcionalidade de exibir informações do paciente. |
| Registrar paciente         | Paciente          | - Uma API de registro de pacientes fornecida por um provedor de serviços de saúde ou integração com um sistema de gestão de pacientes existente pode ser utilizada. |
| Obter paciente pelo nome   | Paciente          | - Se houver um sistema de gestão de pacientes (EHR/EMR) já implementado na instituição, pode-se reutilizar sua funcionalidade de busca de pacientes pelo nome. |
| Registrar exame            | Exame             | - Integração com sistemas de laboratório existentes para registro de exames, se disponível. |
| Exibir resultados de exames| Exame             | - Integração com sistemas de laboratório existentes para visualização de resultados de exames, se disponível. |
| Registrar prontuário       | Prontuário        | - Integração com sistemas de gestão de prontuários eletrônicos (EHR/EMR) existentes na instituição. |
| Exibir informações do prontuário| Prontuário   | - Utilização de funcionalidades de visualização de prontuários de sistemas de gestão de prontuários eletrônicos (EHR/EMR) já implementados. |
| Registrar funcionário      | Funcionário       | - Integração com sistemas de gerenciamento de recursos humanos (HRM) existentes na organização. |
| Registrar consulta         | Consulta          | - Utilização de funcionalidades de registro de consultas de sistemas de gestão de consultas médicas existentes na instituição. |
| Exibir informações da consulta| Consulta        | - Integração com sistemas de gestão de consultas médicas existentes para visualização de informações da consulta. |
| Validar as credenciais     | Utilitários       | - Integração com sistemas de autenticação e autorização (por exemplo, LDAP, OAuth) já implementados na organização. |
| Registrar informações do estoque| Utilitários   | - Integração com sistemas de gestão de estoque existentes na instituição (por exemplo, ERP, sistemas de controle de estoque). |
| Gerar estatísticas         | Utilitários       | - Utilização de ferramentas de análise de dados e geração de relatórios já disponíveis na organização (por exemplo, BI tools). |
| Obter quantidade de medicamentos| Utilitários  | - Integração com sistemas de controle de estoque ou farmácia para obter informações sobre a quantidade de medicamentos disponíveis. |



Serviços | GAPs
-- | --
paciente | Implementar operações   do zero
consulta | Implementar operações   do zero
exame | Implementar operações   do zero
funcionário | Implementar operações   do zero
prontuário | Implementar operações   do zero
utilitários | Implementar operações   do zero



