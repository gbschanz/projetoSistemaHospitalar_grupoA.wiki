## Esquema de Mensagens

| <p>**<< Mensagem >>** <p>Paciente | <p>**<< Mensagem >>** <p>Consulta | <p>**<< Mensagem >>** <p>Exame | <p>**<< Mensagem >>** <p>Prontuario | <p>**<< Mensagem >>** <p>Funcionario |
| ---------------- | ---------------- | ---------------- | ---------------- | ---------------- |
| -idPaciente: int | -idConsulta: int | -idExame: int| -idProntuario: int | -idFuncionario: int |
| -nome: string | -idPaciente: int| -idPaciente: int | -idPaciente: int | -nome: string |
| -idade: int | -data: date | -data: date| -data: date | -cargo: string |
| -sexo: string | -sintomas: string | -tipoExame: string | -diagnostico: string | -departamento: string |
| -telefone: string | -medico: string | -resultado: string | -tratamento: string | -salario: float |
| -endereco: string | -departamento: string | -observacoes: string | -observacoes: string | -dataAdmissao: date |
| | -observacoes: string | -imagem: image | -anamnese: string |

| <p>**<< Mensagem >>** <p>Medicamento | <p>**<< Mensagem >>** <p>Relatorio|
| ---------------- | ---------------- |
| -idMedicamento: int | -idRelatorio: int |
| -nomeMedicamento: string | -dataInicial: date |
| -quantidade: int |  -dataFim: date |

## Interfaces de Serviço

| **<< Interface ServicoPaciente >>** |
|---------------------------|
| + inserirPaciente(paciente: DadosPaciente) |
| + obterPacientePeloNome(nome: string: DadosPaciente) |

| **<< Interface ServicoExame >>** |
|------------------------|
| + registrarExame(exame: DadosExame) |
| + exibirInformacoesExame(idExame: int: DadosExame) |

| **<< Interface ServicoConsulta >>** |
|---------------------------|
| + registrarConsulta(consulta: DadosConsulta) |
| + exibirInformacoesConsulta(idConsulta: int: DadosConsulta) |

| **<< Interface ServicoProntuario >>** |
|------------------------------|
| + registrarProntuario(prontuario: DadosProntuario) |
| + exibirInformacoesProntuario(idProntuario: string: DadosProntuario) |

| **<< Interface ServicoFuncionario >>** |
|------------------------------|
| + registrarFuncionario(funcionario: DadosFuncionario) |

| **<< Interface ServicoRelatorio >>** |
|----------------------------|
| + obterQuantidadeMedicamentos(idMedicamento: int: quantidadeMedicamentos) |
| + gerarEstatisticas(periodo: DadosEstatisticas) |

| **<< Interface ServicoValidar >>** |
|--------------------------|
| + validarDados(DadosValidacao: valido) |


## Políticas e SLA

Interface ServicoPaciente

1. **Política: O atendente, enfermeiro e o médico podem cadastrar um paciente.**
   - **SLA de Desempenho:** O registro de um novo paciente deve ser concluído em menos de 5 segundos em 95% das vezes.
   - **SLA de Disponibilidade:** O sistema deve estar disponível 99.95% do tempo durante o horário de operação da clínica ou hospital.

Interface ServicoExame
2. **Política: O exame deve ser acessado apenas pelo médico e enfermeiro.**
   - **SLA de Segurança:** Acesso ao registro de exames deve requerer autenticação de dois fatores para médicos e enfermeiros, com auditorias de acesso realizadas mensalmente.

Interface ServicoConsulta
3. **Política: Consultas não podem ser atualizadas por alguém fora da administração.**
   - **SLA de Segurança:** Registros de alteração em consultas devem ser auditados, e o sistema deve alertar administradores sobre tentativas não autorizadas de modificação.

Interface ServicoProntuario
4. **Política: Apenas o médico pode fazer o prontuário.**
   - **SLA de Segurança:** Criação e alteração de prontuários só podem ser realizadas por médicos autenticados, com registros detalhados de todas as entradas e alterações.

Interface ServicoFuncionario
5. **Política: O funcionário administrativo é o único que pode fazer o cadastro de médico ou enfermeiro no sistema.**
   - **SLA de Segurança:** Cadastros e alterações nos perfis de médicos e enfermeiros devem ser realizados apenas por administradores autenticados, com logs de todas as atividades registradas.

Interface ServicoRelatorio
6. **Política: A data do relatório e o médico que expede.**
   - **SLA de Confiabilidade:** Relatórios médicos devem sempre incluir a data exata e o nome do médico responsável, sendo verificados automaticamente pelo sistema para garantir a precisão.

Interface ServicoValidar
7. **Política: Os dados devem estar normalizados.**
   - **SLA de Manutenção:** Revisões regulares da base de dados devem ser realizadas trimestralmente para garantir a normalização e correção de quaisquer inconsistências.

## Diagrama UML dos Serviços

#### Paciente
![image](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/57364626/66252114-9755-459c-b59a-8a008ead5091)

#### Exame
![image](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/57364626/937aa2b6-5905-4c15-868a-767f0c075b60)

#### Consulta
![image](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/57364626/03b612ba-6d10-4282-bceb-6a20d65a67d7)

#### Prontuario
![image](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/57364626/beb5de5f-4101-4681-baea-27b86aa01b26)

#### Funcionario
![image](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/57364626/b33ca5d4-a263-4286-8bb5-fbdf96094455)

#### Relatorio
![image](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/57364626/8ce32cd6-8508-4552-9328-a49250b565ba)
