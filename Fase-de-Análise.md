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



### Operações Candidatas a Serviços a partir do Modelo de Processo To Be:

1. **Autenticar Usuário (Logar Sistema):**
   - Descrição: Processo de autenticação de médicos, atendentes e supervisores no sistema MedTech.
   - Ator Principal: Sistema MedTech
   - Entradas: Credenciais do usuário (nome de usuário e senha)
   - Saídas: Status de autenticação (autenticado ou não)
   - Tarefa: Verificar as credenciais e autenticar o usuário.

2. **Consultar Paciente:**
   - Descrição: Processo de consulta de informações de pacientes no sistema MedTech.
   - Ator Principal: Sistema MedTech
   - Entradas: Critérios de pesquisa (nome, ID do paciente, etc.)
   - Saídas: Informações do paciente consultado
   - Tarefa: Buscar e exibir as informações do paciente.

3. **Cadastrar Paciente:**
   - Descrição: Processo de cadastro de novos pacientes no sistema MedTech.
   - Ator Principal: Sistema MedTech
   - Entradas: Dados do paciente (nome, idade, histórico médico, etc.)
   - Saídas: Confirmação de cadastro bem-sucedido
   - Tarefa: Validar e registrar os dados do paciente.

### Operações Candidatas a Serviços a partir da Análise dos Fluxos dos Casos de Uso:

4. **Cadastrar Exame:**
   - Descrição: Processo de cadastro de novos exames para pacientes no sistema MedTech.
   - Ator Principal: Sistema MedTech
   - Entradas: Dados do exame (tipo de exame, resultados, etc.)
   - Saídas: Confirmação de cadastro bem-sucedido
   - Tarefa: Associar o exame ao paciente e registrar no sistema.

5. **Registrar Funcionário:**
   - Descrição: Processo de registro de novos funcionários no sistema MedTech.
   - Ator Principal: Sistema MedTech
   - Entradas: Dados do funcionário (nome, cargo, informações de contato, etc.)
   - Saídas: Confirmação de registro bem-sucedido
   - Tarefa: Validar e registrar os dados do funcionário.

### Análise e Definição das Operações Candidatas a Serviço do Projeto:

Após a análise das operações candidatas a serviços, podemos identificar os seguintes serviços candidatos:

1. **Entidade:** Autenticação de Usuário
2. **Tarefa:** Consultar Paciente, Cadastrar Paciente, Cadastrar Exame, Registrar Funcionário
3. **Utilitário:** Gerenciamento de Dados (validação, registro, associação)

### Análise de Gaps:

1. **Desenvolvimento Necessário:**
   - Implementação de funcionalidades específicas para autenticação de usuário, cadastro de pacientes, exames e funcionários, além do gerenciamento de dados associados.
  
2. **Reuso Possível:**
   - Frameworks de autenticação e segurança podem ser reutilizados para a autenticação de usuário.
   - Bibliotecas de validação de dados podem ser utilizadas para validar entradas nos processos de cadastro.
   - Sistemas de gerenciamento de banco de dados podem ser reutilizados para o armazenamento e recuperação de informações de pacientes, exames e funcionários.

s.