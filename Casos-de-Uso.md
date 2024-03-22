## Supervisor hospitalar
https://www.linkedin.com/advice/1/what-does-hospital-supervisor-do-skills-case-management-wfwbf?lang=pt&originalSubdomain=pt
![TObe-Página-2](https://github.com/notAkuni/projetoSistemaHospitalar_grupoA/assets/102989290/4bcad15d-b8c4-4095-9301-ff28535f7182)


## UC001 - Logar no Sistema
**Função:** Permitir que médicos, atendentes e supervisores façam login no sistema MedTech.  
**Atores:** Médico, Atendente, Supervisor  
**Pré-Condição:** N/A  
**Pós-Condição:** O ator é autenticado no sistema MedTech.

**Fluxo Principal:**
1. O ator acessa a página de login do sistema MedTech.
2. O ator insere suas credenciais (nome de usuário e senha).
3. O sistema verifica as credenciais e autentica o ator.
4. O sistema redireciona o ator para a interface principal do sistema MedTech.

---

## UC002 - Consultar Paciente
**Função:** Permitir que atendentes consultem informações sobre pacientes no sistema MedTech.  
**Atores:** Atendente  
**Pré-Condição:** O atendente está autenticado no sistema MedTech.  
**Pós-Condição:** O atendente acessa as informações do paciente consultado.

**Fluxo Principal:**
1. O atendente acessa a funcionalidade de consulta de paciente na interface do sistema MedTech.
2. O atendente busca pelo paciente utilizando critérios de pesquisa.
3. O sistema exibe as informações do paciente consultado.

---

## UC003 - Cadastrar Paciente
**Função:** Permitir que atendentes cadastrem novos pacientes no sistema MedTech.  
**Atores:** Atendente  
**Pré-Condição:** O atendente está autenticado no sistema MedTech.  
**Pós-Condição:** O paciente é cadastrado com sucesso no sistema MedTech.

**Fluxo Principal:**
1. O atendente acessa a funcionalidade de cadastro de paciente na interface do sistema MedTech.
2. O atendente preenche o formulário de cadastro do paciente com as informações necessárias.
3. O atendente confirma o cadastro do paciente.
4. O sistema valida os dados do paciente.
5. O sistema registra o paciente no sistema MedTech.

---

## UC004 - Cadastrar Exame
**Função:** Permitir que médicos cadastrem novos exames para pacientes no sistema MedTech.  
**Atores:** Médico  
**Pré-Condição:** O médico está autenticado no sistema MedTech.  
**Pós-Condição:** O exame é cadastrado com sucesso no sistema MedTech e associado ao paciente.

**Fluxo Principal:**
1. O médico acessa a funcionalidade de cadastro de exame na interface do sistema MedTech.
2. O médico seleciona o paciente para o qual o exame será cadastrado.
3. O médico preenche os detalhes do exame.
4. O médico confirma o cadastro do exame.
5. O sistema valida os dados do exame.
6. O sistema registra o exame no sistema MedTech e associa-o ao paciente.

---

## UC005 - Cadastrar Prontuário
**Função:** Permitir que médicos cadastrem prontuários para pacientes no sistema MedTech.  
**Atores:** Médico  
**Pré-Condição:** O médico está autenticado no sistema MedTech.  
**Pós-Condição:** O prontuário é cadastrado com sucesso no sistema MedTech e associado ao paciente.

**Fluxo Principal:**
1. O médico acessa a funcionalidade de cadastro de prontuário na interface do sistema MedTech.
2. O médico seleciona o paciente para o qual o prontuário será cadastrado.
3. O médico preenche os detalhes do prontuário.
4. O médico confirma o cadastro do prontuário.
5. O sistema valida os dados do prontuário.
6. O sistema registra o prontuário no sistema MedTech e associa-o ao paciente.

---

## UC006 - Consultar Prontuário
**Função:** Permitir que médicos consultem prontuários de pacientes no sistema MedTech.  
**Atores:** Médico  
**Pré-Condição:** O médico está autenticado no sistema MedTech.  
**Pós-Condição:** O médico acessa as informações do prontuário consultado.

**Fluxo Principal:**
1. O médico acessa a funcionalidade de consulta de prontuário na interface do sistema MedTech.
2. O médico busca pelo prontuário utilizando critérios de pesquisa.
3. O sistema exibe as informações do prontuário consultado.

---

## UC007 - Consultar Exame
**Função:** Permitir que médicos consultem resultados de exames de pacientes no sistema MedTech.  
**Atores:** Médico  
**Pré-Condição:** O médico está autenticado no sistema MedTech.  
**Pós-Condição:** O médico acessa os resultados do exame consultado.

**Fluxo Principal:**
1. O médico acessa a funcionalidade de consulta de exame na interface do sistema MedTech.
2. O médico busca pelo exame utilizando critérios de pesquisa.
3. O sistema exibe os resultados do exame consultado.

---

## UC008 - Registrar Funcionário
**Função:** Permitir que supervisores registrem novos funcionários no sistema MedTech.  
**Atores:** Supervisor  
**Pré-Condição:** O supervisor está autenticado no sistema MedTech.  
**Pós-Condição:** O funcionário é registrado com sucesso no sistema MedTech.

**Fluxo Principal:**
1. O supervisor acessa a funcionalidade de registro de funcionário na interface do sistema MedTech.
2. O supervisor preenche o formulário de cadastro do funcionário com as informações necessárias.
3. O supervisor confirma o cadastro do funcionário.
4. O sistema valida os dados do funcionário.
5. O sistema registra o funcionário no sistema MedTech.

---

## UC009 - Registrar Consulta
**Função:** Permitir que atendentes registrem consultas de pacientes no sistema MedTech.  
**Atores:** Atendente  
**Pré-Condição:** O atendente está autenticado no sistema MedTech.  
**Pós-Condição:** A consulta é registrada com sucesso no sistema MedTech e associada ao paciente.

**Fluxo Principal:**
1. O atendente acessa a funcionalidade de registro de consulta na interface do sistema MedTech.
2. O atendente seleciona o paciente para o qual a consulta será registrada.
3. O atendente preenche os detalhes da consulta.
4. O atendente confirma o registro da consulta.
5. O sistema valida os dados da consulta.
6. O sistema registra a consulta no sistema MedTech e associa-a ao paciente.

---

## UC010 - Controlar Estoque
**Função:** Permitir que supervisores controlem o estoque de materiais médicos no sistema MedTech.  
**Atores:** Supervisor  
**Pré-Condição:** O supervisor está autenticado no sistema MedTech.  
**Pós-Condição:** O estoque é atualizado com sucesso no sistema MedTech.

**Fluxo Principal:**
1. O supervisor acessa a funcionalidade de controle de estoque na interface do sistema MedTech.
2. O supervisor verifica o status atual do estoque e as necessidades de reposição.
3. O supervisor atualiza o estoque conforme necessário.
4. O sistema registra as alterações no estoque.

---

## UC011 - Gerar Estatísticas
**Função:** Permitir que supervisores gerem estatísticas a partir dos dados do sistema MedTech.  
**Atores:** Supervisor  
**Pré-Condição:** O supervisor está autenticado no sistema MedTech.  
**Pós-Condição:** O supervisor acessa as estatísticas geradas a partir dos dados do sistema.

**Fluxo Principal:**
1. O supervisor acessa a funcionalidade de geração de estatísticas na interface do sistema MedTech.
2. O supervisor define os parâmetros e critérios para a geração das estatísticas desejadas.
3. O sistema processa os dados conforme os parâmetros definidos.
4. O sistema apresenta as estatísticas geradas ao supervisor.

---
## UC012 - Registrar Consulta Online
**Função:** Permitir que atendentes registrem consultas online de pacientes no sistema MedTech.  
**Atores:** Atendente  
**Pré-Condição:** O atendente está autenticado no sistema MedTech.  
**Pós-Condição:** A consulta é registrada com sucesso no sistema MedTech e associada ao paciente.

**Fluxo Principal:**
1. O atendente acessa a funcionalidade de registro de consulta online na interface do sistema MedTech.
2. O atendente seleciona o paciente para o qual a consulta será registrada.
3. O atendente preenche os detalhes da consulta online.
4. O atendente confirma o registro da consulta.
5. O sistema valida os dados da consulta.
6. O sistema registra a consulta no sistema MedTech e associa-a ao paciente.



---

