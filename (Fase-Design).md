Claro! Aqui está a formatação para um arquivo README.md para o GitHub, incluindo os esquemas de mensagens, interfaces dos serviços, políticas e SLAs, e diagramas UML:

```markdown
# Engenharia de Software Orientada a Serviço - Fase Design

## Especificação dos Esquemas de Mensagens dos Serviços

### Esquema de Mensagens

**Paciente**
```plaintext
Mensagem: DadosPaciente
- idPaciente: int
- nome: string
- idade: int
- sexo: string
- telefone: string
- endereco: string
```

**Consulta**
```plaintext
Mensagem: DadosConsulta
- idConsulta: int
- idPaciente: int
- data: date
- sintomas: string
- medico: string
- departamento: string
- observacoes: string
```

**Exame**
```plaintext
Mensagem: DadosExame
- idExame: int
- idPaciente: int
- data: date
- tipoExame: string
- resultado: string
- observacoes: string
- imagem: image
```

**Prontuário**
```plaintext
Mensagem: DadosProntuario
- idProntuario: int
- idPaciente: int
- data: date
- diagnostico: string
- tratamento: string
- observacoes: string
- anamnese: string
```

**Funcionário**
```plaintext
Mensagem: DadosFuncionario
- idFuncionario: int
- nome: string
- cargo: string
- departamento: string
- salario: float
- dataAdmissao: date
```

**Medicamento**
```plaintext
Mensagem: DadosMedicamento
- idMedicamento: int
- nomeMedicamento: string
- quantidade: int
```

**Relatório**
```plaintext
Mensagem: DadosRelatorio
- idRelatorio: int
- dataInicial: date
- dataFim: date
```

## Interfaces de Serviço

### Interface ServicoPaciente
```java
public interface ServicoPaciente {
    void inserirPaciente(DadosPaciente paciente);
    DadosPaciente obterPacientePeloNome(String nome);
}
```

### Interface ServicoExame
```java
public interface ServicoExame {
    void registrarExame(DadosExame exame);
    DadosExame exibirInformacoesExame(int idExame);
}
```

### Interface ServicoConsulta
```java
public interface ServicoConsulta {
    void registrarConsulta(DadosConsulta consulta);
    DadosConsulta exibirInformacoesConsulta(int idConsulta);
}
```

### Interface ServicoProntuario
```java
public interface ServicoProntuario {
    void registrarProntuario(DadosProntuario prontuario);
    DadosProntuario exibirInformacoesProntuario(int idProntuario);
}
```

### Interface ServicoFuncionario
```java
public interface ServicoFuncionario {
    void registrarFuncionario(DadosFuncionario funcionario);
}
```

### Interface ServicoRelatorio
```java
public interface ServicoRelatorio {
    int obterQuantidadeMedicamentos(int idMedicamento);
    void gerarEstatisticas(DadosRelatorio periodo);
}
```

### Interface ServicoValidar
```java
public interface ServicoValidar {
    boolean validarDados(Object dadosValidacao);
}
```

## Políticas e SLA's das Operações dos Serviços

### Interface ServicoPaciente
1. **Política:** O atendente, enfermeiro e o médico podem cadastrar um paciente.
   - **SLA de Desempenho:** O registro de um novo paciente deve ser concluído em menos de 5 segundos em 95% das vezes.
   - **SLA de Disponibilidade:** O sistema deve estar disponível 99.95% do tempo durante o horário de operação da clínica ou hospital.

### Interface ServicoExame
2. **Política:** O exame deve ser acessado apenas pelo médico e enfermeiro.
   - **SLA de Segurança:** Acesso ao registro de exames deve requerer autenticação de dois fatores para médicos e enfermeiros, com auditorias de acesso realizadas mensalmente.

### Interface ServicoConsulta
3. **Política:** Consultas não podem ser atualizadas por alguém fora da administração.
   - **SLA de Segurança:** Registros de alteração em consultas devem ser auditados, e o sistema deve alertar administradores sobre tentativas não autorizadas de modificação.

### Interface ServicoProntuario
4. **Política:** Apenas o médico pode fazer o prontuário.
   - **SLA de Segurança:** Criação e alteração de prontuários só podem ser realizadas por médicos autenticados, com registros detalhados de todas as entradas e alterações.

### Interface ServicoFuncionario
5. **Política:** O funcionário administrativo é o único que pode fazer o cadastro de médico ou enfermeiro no sistema.
   - **SLA de Segurança:** Cadastros e alterações nos perfis de médicos e enfermeiros devem ser realizados apenas por administradores autenticados, com logs de todas as atividades registradas.

### Interface ServicoRelatorio
6. **Política:** A data do relatório e o médico que expede devem ser especificados.
   - **SLA de Confiabilidade:** Relatórios médicos devem sempre incluir a data exata e o nome do médico responsável, sendo verificados automaticamente pelo sistema para garantir a precisão.

### Interface ServicoValidar
7. **Política:** Os dados devem estar normalizados.
   - **SLA de Manutenção:** Revisões regulares da base de dados devem ser realizadas trimestralmente para garantir a normalização e correção de quaisquer inconsistências.

## Diagramas UML (Classe) dos Serviços

### Paciente

```plantuml
@startuml
class DadosPaciente {
  int idPaciente
  String nome
  int idade
  String sexo
  String telefone
  String endereco
}

interface ServicoPaciente {
  +inserirPaciente(paciente: DadosPaciente)
  +obterPacientePeloNome(nome: String): DadosPaciente
}
@enduml
```

### Exame

```plantuml
@startuml
class DadosExame {
  int idExame
  int idPaciente
  Date data
  String tipoExame
  String resultado
  String observacoes
  Image imagem
}

interface ServicoExame {
  +registrarExame(exame: DadosExame)
  +exibirInformacoesExame(idExame: int): DadosExame
}
@enduml
```

### Consulta

```plantuml
@startuml
class DadosConsulta {
  int idConsulta
  int idPaciente
  Date data
  String sintomas
  String medico
  String departamento
  String observacoes
}

interface ServicoConsulta {
  +registrarConsulta(consulta: DadosConsulta)
  +exibirInformacoesConsulta(idConsulta: int): DadosConsulta
}
@enduml
```

### Prontuário

```plantuml
@startuml
class DadosProntuario {
  int idProntuario
  int idPaciente
  Date data
  String diagnostico
  String tratamento
  String observacoes
  String anamnese
}

interface ServicoProntuario {
  +registrarProntuario(prontuario: DadosProntuario)
  +exibirInformacoesProntuario(idProntuario: int): DadosProntuario
}
@enduml
```

### Funcionário

```plantuml
@startuml
class DadosFuncionario {
  int idFuncionario
  String nome
  String cargo
  String departamento
  float salario
  Date dataAdmissao
}

interface ServicoFuncionario {
  +registrarFuncionario(funcionario: DadosFuncionario)
}
@enduml
```

### Relatório

```plantuml
@startuml
class DadosRelatorio {
  int idRelatorio
  Date dataInicial
  Date dataFim
}

interface ServicoRelatorio {
  +obterQuantidadeMedicamentos(idMedicamento: int): int
  +gerarEstatisticas(periodo: DadosRelatorio)
}
@enduml
```
```

Cole este conteúdo no arquivo README.md do seu repositório GitHub. Isso permitirá que qualquer pessoa veja a especificação dos esquemas de mensagens, interfaces dos serviços, políticas e SLAs, e os diagramas UML dos serviços.