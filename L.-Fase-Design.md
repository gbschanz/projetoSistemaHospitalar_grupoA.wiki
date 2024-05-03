![Diagrama_classe-Página-2 drawio](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/102989290/75fb87d5-6e92-46d0-9170-2c5e3bfd5d02)


# Esquema de Mensagens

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

# Interfaces de Serviço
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


#3