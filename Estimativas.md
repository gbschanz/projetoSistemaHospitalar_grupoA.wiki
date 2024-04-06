
| Caso de Uso                                        | Inter. | Reg. Neg. | Entidades | Manip. Dados | Total |
|-----------------------------------------------------|--------|-----------|-----------|--------------|-------|
| Logar no Sistema                                   | 3      | 1         | 1         | 1            | 6     |
| Consultar Paciente                                 | 3      | 1         | 2         | 1            | 7     |
| Cadastrar Paciente                                 | 3      | 1         | 2         | 2            | 8     |
| Cadastrar Exame                                    | 3      | 1         | 2         | 2            | 8     |
| Cadastrar Prontuário                               | 3      | 1         | 2         | 2            | 8     |
| Consultar Prontuário                               | 3      | 1         | 2         | 1            | 7     |
| Consultar Exame                                    | 3      | 1         | 2         | 1            | 7     |
| Registrar Funcionário                              | 3      | 1         | 1         | 2            | 7     |
| Registrar Consulta                                 | 3      | 1         | 2         | 2            | 8     |
| Controlar Estoque                                  | 3      | 1         | 1         | 3            | 8     |
| Gerar Estatísticas                                 | 3      | 1         | 1         | 1            | 6     |
| **Total**                                          | **33** | **11**    | **18**    | **18**       | **80**|






1. UC001 - Logar no Sistema:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: O usuário acessa o sistema (1)
   - Entidades: Funcionário (1)
   - Tipo de manipulação: Ler (1)
   - Descrição: Um ator (médico, atendente, supervisor) acessa a página de login do sistema MedTech, insere suas credenciais e é autenticado no sistema.

2. UC002 - Consultar Paciente:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Acesso controlado às informações do paciente (1)
   - Entidades: Paciente, Funcionário (2)
   - Tipo de manipulação: Leitura (1)
   - Descrição: Um atendente acessa a funcionalidade de consulta de paciente, busca pelo paciente e visualiza suas informações.

3. UC003 - Cadastrar Paciente:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Validação de dados do paciente (1)
   - Entidades: Paciente, Funcionário (2)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um atendente acessa a funcionalidade de cadastro de paciente, preenche o formulário com as informações do paciente e o cadastra no sistema.

4. UC004 - Cadastrar Exame:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Validar informações do exame (1)
   - Entidades: Paciente, Exame (2)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um médico acessa a funcionalidade de cadastro de exame, seleciona o paciente, preenche os detalhes do exame e o cadastra no sistema.

5. UC005 - Cadastrar Prontuário:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Validar informações do prontuário (1)
   - Entidades: Paciente, Prontuário (2)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um médico acessa a funcionalidade de cadastro de prontuário, seleciona o paciente, preenche os detalhes do prontuário e o cadastra no sistema.

6. UC006 - Consultar Prontuário:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Acesso controlado às informações do prontuário (2)
   - Entidades: Paciente, Prontuário (2)
   - Tipo de manipulação: Ler (1)
   - Descrição: Um médico acessa a funcionalidade de consulta de prontuário, busca pelo prontuário do paciente e visualiza suas informações.

7. UC007 - Consultar Exame:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Acesso controlado aos resultados dos exames (1)
   - Entidades: Paciente, Exame (2)
   - Tipo de manipulação: Ler (1)
   - Descrição: Um médico acessa a funcionalidade de consulta de exame, busca pelo exame do paciente e visualiza seus resultados.

8. UC008 - Registrar Funcionário:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Validar informações do funcionário (1)
   - Entidades: Funcionário (1)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um supervisor acessa a funcionalidade de registro de funcionário, preenche o formulário com as informações do novo funcionário e o cadastra no sistema.

9. UC009 - Registrar Consulta:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Validar informações de consulta (1)
   - Entidades: Paciente, Consulta (2)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um atendente acessa a funcionalidade de registro de consulta, seleciona o paciente, preenche os detalhes da consulta e a registra no sistema.

10. UC010 - Controlar Estoque:
    - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
    - Regras de Negócio: Atualização do estoque de materiais médicos (1)
    - Entidades: Tarefa  (1)
    - Tipo de manipulação: Atualizar (3)
    - Descrição: Um supervisor acessa a funcionalidade de controle de estoque, verifica o status atual do estoque e realiza atualizações conforme necessário.

11. UC011 - Gerar Estatísticas:
    - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
    - Regras de Negócio: Processamento de dados para geração de estatísticas (1)
    - Entidades: Controlar estoque (1)
    - Tipo de manipulação: Ler (1)
    - Descrição: Um supervisor acessa a funcionalidade de geração de estatísticas, define os parâmetros desejados e o sistema processa os dados para apresentar as estatísticas geradas.
