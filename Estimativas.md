
Para adicionar as colunas Coeficiente, PA, DA e PUC à tabela, podemos fazer o seguinte:

Aqui está a tabela atualizada com os coeficientes adicionados:

| Caso de Uso                                        | Inter. | Reg. Neg. | Entidades | Manip. Dados |    PNAS    | Coeficiente | PA  | PUC |
|----------------------------------------------------|--------|-----------|-----------|--------------|------------|-------------|-----|-----|
| Logar no Sistema                                   | 3      | 1         | 1         | 1            | 6          | 1           | 6   | 3.8 |
| Consultar Paciente                                 | 3      | 2         | 1         | 1            | 7          | 1           | 7   | 4.5 |
| Cadastrar Paciente                                 | 3      | 1         | 1         | 2            | 7          | 1           | 7   | 4.5 |
| Cadastrar Exame                                    | 3      | 1         | 1         | 2            | 7          | 1           | 7   | 4.5 |
| Cadastrar Prontuário                               | 3      | 1         | 1         | 2            | 7          | 1           | 7   | 4.5 |
| Consultar Prontuário                               | 3      | 1         | 1         | 1            | 6          | 1           | 6   | 3.8 |
| Consultar Exame                                    | 3      | 1         | 1         | 1            | 6          | 1           | 6   | 3.8 |
| Registrar Funcionário                              | 3      | 1         | 1         | 2            | 7          | 1           | 7   | 4.5 |
| Registrar Consulta                                 | 3      | 1         | 1         | 2            | 7          | 1           | 7   | 4.5 |
| Controlar Estoque                                  | 3      | 1         | 1         | 3            | 8          | 1           | 8   | 5.1 |
| Gerar Estatísticas                                 | 3      | 1         | 3         | 1            | 8          | 1           | 8   | 5.1 |
| **Total**                                          | **33** | **12**    | **13**    | **18**       | **76**     |

Esforço $`\rightarrow E`$
Esforço $`\rightarrow E`$
Esforço $`\rightarrow E`$
Esforço $`\rightarrow E`$

Esforço: $` \text{PUC} \times \text{Produtividade} \rightarrow 48.6 \times 20 = 972 horas`$

Prazo: $` \frac{\text{Esforço}}{\text{Horas p/ dia} \times \text{Equipe}} \rightarrow \frac{972}{8 \times 2} \approx 61 dias`$

Custo: $` Esforço \times \text{Valor p/ hora} \rightarrow 972 \times 70 = R\$ 68.040`$




1. UC001 - Logar no Sistema:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Todos os campos devem ser preenchidos. (1)
   - Entidades: Funcionário (1)
   - Tipo de manipulação: Ler (1)
   - Descrição: Um ator (médico, atendente, supervisor) acessa a página de login do sistema MedTech, insere suas credenciais e é autenticado no sistema.

2. UC002 - Consultar Paciente:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Apenas funcionários devem ter acesso às informações. Informações limitadas são disponibilizadas aos funcionários. (2)
   - Entidades: Funcionário (1)
   - Tipo de manipulação: Leitura (1)
   - Descrição: Um atendente acessa a funcionalidade de consulta de paciente, busca pelo paciente e visualiza suas informações.

3. UC003 - Cadastrar Paciente:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Todos os campos obrigatórios devem ser preenchidos. (1)
   - Entidades: Funcionário (1)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um atendente acessa a funcionalidade de cadastro de paciente, preenche o formulário com as informações do paciente e o cadastra no sistema.

4. UC004 - Cadastrar Exame:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Todos os campos obrigatórios devem ser preenchidos.(1)
   - Entidades: Exame (1)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um médico acessa a funcionalidade de cadastro de exame, seleciona o paciente, preenche os detalhes do exame e o cadastra no sistema.

5. UC005 - Cadastrar Prontuário:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Todos os campos obrigatórios devem ser preenchidos. (1)
   - Entidades: Prontuário (1)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um médico acessa a funcionalidade de cadastro de prontuário, seleciona o paciente, preenche os detalhes do prontuário e o cadastra no sistema.

6. UC006 - Consultar Prontuário:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Apenas funcionário tem acesso às informações. (1)
   - Entidades: Prontuário (1)
   - Tipo de manipulação: Ler (1)
   - Descrição: Um médico acessa a funcionalidade de consulta de prontuário, busca pelo prontuário do paciente e visualiza suas informações.

7. UC007 - Consultar Exame:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Apenas funcionário tem acesso às informações. (1)
   - Entidades: Exame (1)
   - Tipo de manipulação: Ler (1)
   - Descrição: Um médico acessa a funcionalidade de consulta de exame, busca pelo exame do paciente e visualiza seus resultados.

8. UC008 - Registrar Funcionário:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Todos os campos obrigatórios devem ser preenchidos. (1)
   - Entidades: Funcionário (1)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um supervisor acessa a funcionalidade de registro de funcionário, preenche o formulário com as informações do novo funcionário e o cadastra no sistema.

9. UC009 - Registrar Consulta:
   - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
   - Regras de Negócio: Todos os campos obrigatórios devem ser preenchidos. (1)
   - Entidades: Consulta (1)
   - Tipo de manipulação: Criar (2)
   - Descrição: Um atendente acessa a funcionalidade de registro de consulta, seleciona o paciente, preenche os detalhes da consulta e a registra no sistema.

10. UC010 - Controlar Estoque:
    - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
    - Regras de Negócio: Não podem existir medicamentos com estoque zerado. (1)
    - Entidades: Estoque (1)
    - Tipo de manipulação: Atualizar (3)
    - Descrição: Um supervisor acessa a funcionalidade de controle de estoque, verifica o status atual do estoque e realiza atualizações conforme necessário.

11. UC011 - Gerar Estatísticas:
    - Tipo de interação: Um usuário interagindo através de interface gráfica (3)
    - Regras de Negócio: Estatísticas devem ser geradas a cada atualização do estoque. (1)
    - Entidades: Consulta, Exame, Prontuário, Funcionário, Estoque (3)
    - Tipo de manipulação: Ler (1)
    - Descrição: Um supervisor acessa a funcionalidade de geração de estatísticas, define os parâmetros desejados e o sistema processa os dados para apresentar as estatísticas geradas.

