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
| + obterPacientePeloNome(nome: DadosPaciente) |

| **<< Interface ServicoExame >>** |
|------------------------|
| + registrarExame(exame: DadosExame) |
| + exibirInformacoesExame(idExame: DadosExame) |

| **<< Interface ServicoConsulta >>** |
|---------------------------|
| + registrarConsulta(consulta: DadosConsulta) |
| + exibirInformacoesConsulta(idConsulta: DadosConsulta) |

| **<< Interface ServicoProntuario >>** |
|------------------------------|
| + registrarProntuario(prontuario: DadosProntuario) |
| + exibirInformacoesProntuario(idProntuario: DadosProntuario) |

| **<< Interface ServicoFuncionario >>** |
|------------------------------|
| + registrarFuncionario(funcionario: DadosFuncionario) |

| **<< Interface ServicoRelatorio >>** |
|----------------------------|
| + obterQuantidadeMedicamentos(idMedicamento: quantidadeMedicamentos) |
| + gerarEstatisticas(periodo: DadosEstatisticas) |

| **<< Interface ServicoValidar >>** |
|--------------------------|
| + validarDados(DadosValidacao: valido) |


## Políticas e SLA

**Interface ServicoPaciente**
- Política: As primeiras letras do nome dos pacientes devem ser maiúsculas. O número do telefone deve ser composto apenas de números.
- SLA: A inserção do paciente deve ser concluída em menos de 10 segundos, a obtenção das informações do paciente deve ser concluída em menos de 3 segundos.

**Interface ServicoExame**
- Política: Caso o exame possua imagem, ela deve estar no formato .jpeg
- SLA: O processamento do registro não deve passar de 5 segundos.

**Interface ServicoConsulta**
- Política: Consultas não podem ser registradas para dias passados.
- SLA: O registro da consulta deve ser concluído em menos de 5 segundos, a exibição das informações da consulta deve ser concluída em menos de 3 segundos

**Interface ServicoProntuario**
- Política: A anamnese deve estar completamente preenchida.
- SLA: O registro do prontuário deve ser concluído em menos de 5 segundos, a exibição das informações do prontuário deve ser concluída em menos de 3 segundos.

**Interface ServicoFuncionario**
- Política: O funcionário não pode estar associado a mais de um departamento.
- SLA: O registro do funcionario deve ser concluído em menos de 5 segundos.

**Interface ServicoRelatorio**
- Política: A data do relatorio solicitado não pode ser de dias futuros.
- SLA: A geração do relatório não deve ultrapassar 10 segundos.

**Interface ServicoValidar**
- Política: Os dados devem estar normalizados.
- SLA: A validação dos dados deve ser concluída em menos de 1 segundo.


## Diagrama UML dos Serviços
