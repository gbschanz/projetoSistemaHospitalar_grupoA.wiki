
![TObe-Página-2 drawio](https://github.com/notAkuni/projetoSistemaHospitalar_grupoA/assets/102989290/037d8f8f-e36f-4980-93a8-ae536cebeda5)

### UC001 - Logar

**Identificação:** UC001 - Logar  
**Função:** Permitir que o médico faça login na plataforma para acessar os recursos disponíveis.  
**Atores:** Médico  
**Pré-Condição:** O médico possui uma conta registrada na plataforma  
**Pós-Condição:** O médico é autenticado e redirecionado para a interface principal da plataforma.  

#### Fluxo Principal  
1. O médico acessa a página de login da plataforma.
2. O sistema solicita que o médico insira suas credenciais (nome de usuário e senha).
3. O médico insere suas credenciais e confirma.
4. O sistema verifica as credenciais e autentica o médico.
5. O sistema redireciona o médico para a interface principal da plataforma.

---

### UC002 - Registrar Paciente

**Identificação:** UC002 - Registrar Paciente  
**Função:** Permitir que um médico registre um novo paciente no sistema.  
**Atores:** Médico  
**Pré-Condição:** O médico está autenticado na plataforma  
**Pós-Condição:** O paciente é registrado com sucesso no sistema.  

#### Fluxo Principal  
1. O médico acessa a funcionalidade de registro de pacientes na interface da plataforma.
2. O médico preenche os campos obrigatórios do formulário de registro do paciente (por exemplo, nome, data de nascimento, sexo, contato).
3. O médico confirma os detalhes inseridos.
4. O sistema valida os dados do paciente.
5. O sistema registra o paciente no sistema.
6. O sistema exibe uma confirmação de registro bem-sucedido.

---

### UC003 - Realizar Exames Clínicos

**Identificação:** UC003 - Realizar Exames Clínicos  
**Função:** Permitir que um médico realize exames clínicos em um paciente no sistema  
**Atores:** Médico  
**Pré-Condição:** O médico está autenticado na plataforma e o paciente está registrado no sistema.  
**Pós-Condição:** Os exames clínicos são realizados com sucesso no sistema e associados ao paciente.  

#### Fluxo Principal  
1. O médico acessa a funcionalidade de realizar exames clínicos na interface da plataforma.
2. O médico seleciona o paciente para o qual os exames clínicos serão realizados.
3. O médico executa os exames clínicos necessários (por exemplo, exame físico, ausculta, avaliação visual).
4. O médico registra os resultados dos exames clínicos realizados.
5. O sistema associa os resultados dos exames clínicos ao paciente.
6. O sistema exibe uma confirmação de realização bem-sucedida dos exames clínicos.

---

### UC004 - Registrar Exame

**Identificação:** UC004 - Registrar Exame  
**Função:** Permitir que um médico registre um exame para um paciente no sistema.  
**Atores:** Médico  
**Pré-Condição:** O médico está autenticado na plataforma e o paciente está registrado no sistema.  
**Pós-Condição:** O exame é registrado com sucesso no sistema e associado ao paciente.  

#### Fluxo Principal  
1. O médico acessa a funcionalidade de registro de exames na interface da plataforma.
2. O médico seleciona o paciente para o qual o exame será registrado.
3. O médico preenche os detalhes do exame (por exemplo, tipo de exame, data, resultados).
4. O médico confirma os detalhes inseridos.
5. O sistema valida os dados do exame.
6. O sistema registra o exame no sistema e associa-o ao paciente.
7. O sistema exibe uma confirmação de registro bem-sucedido do exame.
