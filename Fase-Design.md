

### 1. Serviço de Paciente:

#### Mensagem de Solicitação para Registrar Paciente:
```json
{
  "nome": "string",
  "idade": "integer",
  "sexo": "string",
  "telefone": "string",
  "endereco": "string",
  "outras_informacoes": "string"
}
```

#### Mensagem de Resposta para Registro de Paciente:
```json
{
  "id": "integer",
  "mensagem": "string",
  "sucesso": "boolean"
}
```

#### Mensagem de Solicitação para Obter Paciente pelo Nome:
```json
{
  "nome": "string"
}
```

#### Mensagem de Resposta ao Obter Paciente pelo Nome:
```json
{
  "pacientes": [
    {
      "id": "integer",
      "nome": "string",
      "idade": "integer",
      "sexo": "string",
      "telefone": "string",
      "endereco": "string",
      "outras_informacoes": "string"
    }
  ]
}
```

### 2. Serviço de Consulta:

#### Mensagem de Solicitação para Registrar Consulta:
```json
{
  "id_paciente": "integer",
  "data": "string",
  "sintomas": "string",
  "diagnostico": "string",
  "tratamento": "string",
  "observacoes": "string"
}
```

#### Mensagem de Resposta para Registro de Consulta:
```json
{
  "id": "integer",
  "mensagem": "string",
  "sucesso": "boolean"
}
```



### 3. Serviço de Exame:

#### Mensagem de Solicitação para Registrar Exame:
```json
{
  "id_paciente": "integer",
  "tipo_exame": "string",
  "data": "string",
  "resultado": "string",
  "observacoes": "string"
}
```

#### Mensagem de Resposta para Registro de Exame:
```json
{
  "id": "integer",
  "mensagem": "string",
  "sucesso": "boolean"
}
```

### 4. Serviço de Prontuário:

#### Mensagem de Solicitação para Registrar Prontuário:
```json
{
  "id_paciente": "integer",
  "data": "string",
  "anamnese": "string",
  "diagnostico": "string",
  "tratamento": "string",
  "observacoes": "string"
}
```

#### Mensagem de Resposta para Registro de Prontuário:
```json
{
  "id": "integer",
  "mensagem": "string",
  "sucesso": "boolean"
}
```



### 5. Serviço de Funcionário:

#### Mensagem de Solicitação para Registrar Funcionário:
```json
{
  "nome": "string",
  "cargo": "string",
  "departamento": "string",
  "salario": "number",
  "data_admissao": "string"
}
```

#### Mensagem de Resposta para Registro de Funcionário:
```json
{
  "id": "integer",
  "mensagem": "string",
  "sucesso": "boolean"
}
```

### 6. Serviço Utilitários:

#### Mensagem de Solicitação para Validar Credenciais:
```json
{
  "usuario": "string",
  "senha": "string"
}
```

#### Mensagem de Resposta para Validação de Credenciais:
```json
{
  "valido": "boolean",
  "mensagem": "string"
}
```

#### Mensagem de Solicitação para Registrar Informações do Estoque:
```json
{
  "id_produto": "integer",
  "quantidade": "integer",
  "acao": "string" // "adicionar" ou "remover"
}
```

#### Mensagem de Resposta para Registro de Informações do Estoque:
```json
{
  "mensagem": "string",
  "sucesso": "boolean"
}
```

#### Mensagem de Solicitação para Gerar Estatísticas:
```json
{
  "periodo": "string",
  "tipo": "string" // "pacientes", "consultas", etc.
}
```

#### Mensagem de Resposta para Geração de Estatísticas:
```json
{
  "estatisticas": {
    "total": "integer",
    "media": "number",
    "maximo": "number",
    "minimo": "number"
  }
}
```

#### Mensagem de Solicitação para Obter Quantidade de Medicamentos:
```json
{
  "nome_medicamento": "string"
}
```

#### Mensagem de Resposta para Obtenção de Quantidade de Medicamentos:
```json
{
  "quantidade": "integer",
  "unidade": "string"
}
```

