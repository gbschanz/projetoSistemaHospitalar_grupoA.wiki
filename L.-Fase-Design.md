![Diagrama_classe-Página-2 drawio](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/102989290/75fb87d5-6e92-46d0-9170-2c5e3bfd5d02)


## Esquema de Mensagens

| <p>**<< Mensagem >>** <p>Paciente |
| ---------------- |
| -id: int|
| -nome: string |
| -idade: int |
| -sexo: string |
| -telefone: string |
| -endereco: string |


| <p>**<< Mensagem >>** <p>Consulta |
| ---------------- |
| -id: int|
| -idPaciente: int|
| -data: date|
| -sintomas: string |
| -diagnostico: string |
| -tratamento: string |
| -observacoes: string |


| <p>**<< Mensagem >>** <p>Exame|
| ---------------- |
| -id: int|
| -idPaciente: int|
| -tipoExame: string|
| -data: date|
| -resultado: string |
| -observacoes: string |


| <p>**<< Mensagem >>** <p>Prontuario|
| ---------------- |
| -id: int|
| -idPaciente: int|
| -data: date|
| -diagnostico: string|
| -tratamento: string|
| -observacoes: string |
| -anamnese: string |


| <p>**<< Mensagem >>** <p>Funcionario|
| ---------------- |
| -id: int|
| -nome: string|
| -cargo: string|
| -departamento: string|
| -salario: number|
| -dataAdmissao: string|


| <p>**<< Mensagem >>** <p>Medicamento|
| ---------------- |
| -idMedicamento: int|
| -nomeMedicamento: string|

## Interfaces de Serviço
| **<< Interface ServicoExame >>** |
|------------------------|
| + registrarExame(dadosExame: idExame) |
| + exibirInformacoes(idExame: idExame) |

| **<< Interface ServicoRelatorio >>** |
|----------------------------|
| + obterQuantidadeMedicamentos(quantidadeMedicamentos) |
| + gerarEstatisticas(periodo: DadosEstatisticas) |

| **<< Interface ServicoPaciente >>** |
|---------------------------|
| + inserirPaciente(DadosPacientes: IdPacientes) |
| + obterPacientePeloNome(nome: DadosPacientes) |

| **<< Interface ServicoValidar >>** |
|--------------------------|
| + validarDados(DadosValidacao: valido) |

| **<< Interface ServicoProntuario >>** |
|------------------------------|
| + registrarProntuario(dadosProntuario: idProntuario) |
| + exibirInformacoesProntuario(idProntuario: informacoesProntuario) |

| **<< Interface ServicoConsulta >>** |
|---------------------------|
| + registrarConsulta(Consulta: DadosConsulta) |
| + exibirInformacoesConsulta(idConsulta: DadosConsulta) |


## Políticas e SLA
| Interface ServicoExame                                   |
|----------------------------------------------------------|
| + registrarExame(dadosExame: idExame)                    |
|   - Política: Os exames devem ser registrados no sistema |
|   - SLA: O registro do exame deve ser concluído em no máximo 1 minuto |
| | Input: idExame: integer                                |
| | Output: resultadosExames: DadosExame                   |

| Interface ServicoRelatorio                               |
|----------------------------------------------------------|
| + obterQuantidadeMedicamentos(quantidadeMedicamentos)    |
|   - Política: Fornecer a quantidade de medicamentos disponíveis no sistema |
|   - SLA: A obtenção da quantidade de medicamentos deve ser concluída em menos de 5 segundos |
| + gerarEstatisticas(periodo: DadosEstatisticas)          |
|   - Política: Gerar estatísticas com base nos dados fornecidos |
|   - SLA: A geração das estatísticas deve ser concluída em no máximo 1 minuto |

| Interface ServicoPaciente                                |
|----------------------------------------------------------|
| + inserirPaciente(DadosPacientes: IdPacientes)           |
|   - Política: Inserir novos pacientes no sistema         |
|   - SLA: A inserção do paciente deve ser concluída em menos de 10 segundos |
| + obterPacientePeloNome(nome: DadosPacientes)            |
|   - Política: Obter informações de um paciente pelo nome |
|   - SLA: A obtenção das informações do paciente deve ser concluída em menos de 3 segundos |

| Interface ServicoValidar                                 |
|----------------------------------------------------------|
| + validarDados(DadosValidacao: valido)                   |
|   - Política: Validar os dados fornecidos                |
|   - SLA: A validação dos dados deve ser concluída em menos de 1 segundo |

| Interface ServicoProntuario                              |
|----------------------------------------------------------|
| + registrarProntuario(dadosProntuario: idProntuario)     |
|   - Política: Registrar informações de prontuário no sistema |
|   - SLA: O registro do prontuário deve ser concluído em menos de 5 segundos |
| + exibirInformacoesProntuario(idProntuario: informacoesProntuario) |
|   - Política: Exibir as informações de prontuário        |
|   - SLA: A exibição das informações do prontuário deve ser concluída em menos de 3 segundos |

| Interface ServicoConsulta                                |
|----------------------------------------------------------|
| + registrarConsulta(Consulta: DadosConsulta)             |
|   - Política: Registrar informações de consulta no sistema |
|   - SLA: O registro da consulta deve ser concluído em menos de 5 segundos |
| + exibirInformacoesConsulta(idConsulta: DadosConsulta)   |
|   - Política: Exibir as informações da consulta         |
|   - SLA: A exibição das informações da consulta deve ser concluída em menos de 3 segundos |
