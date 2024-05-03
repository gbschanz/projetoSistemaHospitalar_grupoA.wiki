
![Diagrama_classe drawio](https://github.com/gbschanz/projetoSistemaHospitalar_grupoA/assets/102989290/bc559935-6d99-4260-99f5-3feaf9bef7f5)


+------------------+        +----------------------+       +---------------------+
|  <<interface     |        | <<interface          |       | <<interface         |
|  ServicoPaciente |------->| ServicoExame         |<------| ServicoConsulta     |
+------------------+        +----------------------+       +---------------------+
         *                           *                             *
         |                           |                             |
         v                           v                             v
+-------------------+      +-------------------+       +---------------------+
| Paciente          |      | Exame             |       | Consulta            |
+-------------------+      +-------------------+       +---------------------+
| + inserirPaciente()|      | + registrarExame()|       | + registrarConsulta()|
| + obterPaciente...|      | + exibirResult... |       | + exibirInform...   |
+-------------------+      +-------------------+       +---------------------+

+-------------------+       +---------------------+
| <<interface       |       | <<interface         |
| ServicoProntuario|       | ServicoRelatorio    |
+-------------------+       +---------------------+
         *                             *
         |                             |
         v                             v
+-------------------+       +---------------------+
| Prontuário        |       | Relatório           |
+-------------------+       +---------------------+
| + registrarPront..|       | + obterQuant...     |
| + exibirInform... |       | + gerarEstat...     |
+-------------------+       +---------------------+

+-------------------+
| <<interface       |
| ServicoValidar    |
+-------------------+
         *
         |
         v
+-------------------+
| Validar           |
+-------------------+
| + validarDados()  |
+-------------------+
