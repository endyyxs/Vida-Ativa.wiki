# ⏱️ Especificação e Relatório de Testes: Duração da Rotina (T15 / T16)

**Responsável:** Douglas S.  
**Foco:** RN04 e RN-A02 – Restrição de Segurança Clínica: Validação dos Limites de Tempo para Rotinas de Exercícios de Idosos.

---

## 1. Modelagem de Teste de API - Análise de Valor de Borda (BVA)

Endpoint:  `POST /API/rotinas

### Partições e Fronteiras de Limite (BVA)
A regra de negócio exige que toda rotina focada em usuários idosos possua uma duração total estritamente contida no intervalo de **10 a 30 minutos** para mitigar riscos de lesão ou exaustão física.


| ID Borda | Tipo de Limite | Valor Avaliado | Resultado Esperado |
| :---: | :--- | :---: | :--- |
| **BVA-01** | Limite Inferior Inválido | `9 minutos` | Inválido (Erro de valor insuficiente) |
| **BVA-02** | Limite Inferior Válido  | `10 minutos` | Válido (Sucesso na persistência) |
| **BVA-03** | Limite Superior Válido | `30 minutos` | Válido (Sucesso na persistência - *Ref. T15*) |
| **BVA-04** | Limite Superior Inválido | `31 minutos` | Inválido (Erro de tempo excedido - *Ref. T16*) |


### Casos de Teste API

#### CT01 - Violação por Decréscimo do Limite Inferior (Falha)
```json
{
  "nome": "Mobilidade Matinal",
  "duracao_total": 9,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [1]
}
```

Resultado esperado: O sistema bloqueia o salvamento e exige um tempo mínimo de 10 minutos.

#### CT02 - Validação do Limite inferior Exato (Sucesso - T15)
```json
{
  "nome": "Rotina de Alongamento Idoso Ativo",
  "duracao_total": 10,
  "perfil_alvo": "ATIVO_LEVE",
  "exerciciosIds": [1, 2, 3]
}
```

Resultado esperado: Rotina atualizada/cadastrada com sucesso no banco Neon.


#### CT03 - Validação do Limite superior Exato (Sucesso - T15)
```json
{
  "nome": "Rotina de Alongamento Idoso Ativo",
  "duracao_total": 30,
  "perfil_alvo": "ATIVO_LEVE",
  "exerciciosIds": [1, 2, 3]
}
```

Resultado esperado: Rotina atualizada/cadastrada com sucesso no banco Neon.


#### CT04 - Violação por Acréscimo do Limite Superior (Falha - T16)
```json
{
  "nome": "Rotina de Alongamento Idoso Ativo",
  "duracao_total": 31,
  "perfil_alvo": "ATIVO_LEVE",
  "exerciciosIds": [1, 2, 3]
}
```


Resultado esperado: O sistema bloqueia o salvamento e retorna erro informando que o limite de 30 minutos foi excedido.

## 2. Documentação da API
Endpoint: POST /API/rotinas

Descrição: Cria uma rotina de exercícios associada aos perfis cadastrados. O endpoint intercepta payloads cujos valores numéricos burlem os limites clínicos de segurança.

Requisição
Headers: Content-Type: application/json

Body:
```json
{
  "nome": "string",
  "duracao_total": "number",
  "perfil_alvo": "string",
  "exerciciosIds": "array"
}
```
Respostas
200 - Sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Rotina cadastrada com sucesso! "
}
```
400 - Requisição Inválida (Violação de Regra Clínica)
```json
{
  "status": "erro",
  "mensagem": "Erro ao salvar alterações: A duração da rotina para idosos deve ser entre 10 e 30 minutos."
}
```

## 3. Implementação no Postman
URL: POST http://localhost:3000/API/rotinas

Headers: Content-Type = application/json

Caso de Teste 01 - Falha (Abaixo do Limite Mínimo - 9 min)

Body (Request):

```json
{
  "nome": "Rotina Alongamento Rápida",
  "duracao_total": 9,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [4]
}
```

Testes (Postman - Tests):

```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de limite clínico mínimo ativada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("entre 10 e 30 minutos");
});
``` 

Caso de Teste 02 - Sucesso (Borda Limite 10 min)
Body (Request):
```json
{
  "nome": "Rotina Alongamento Moderação",
  "duracao_total": 10,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [4, 5]
}
```

Testes (Postman - Tests):


```
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Confirmação de sucesso no corpo da resposta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("sucesso");
});
```

Caso de Teste 03 - Sucesso (Borda Limite 30 min)
Body (Request):
```json
{
  "nome": "Rotina Alongamento Moderação",
  "duracao_total": 30,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [4, 5]
}
```

Testes (Postman - Tests):


```
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Confirmação de sucesso no corpo da resposta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("sucesso");
});
```

Caso de Teste 04 - Falha (Extrapolou Limite Máximo - 31 min)

Body (Request):

```json
{
  "nome": "Rotina Alongamento Intensa",
  "duracao_total": 31,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [4, 5]
}
```

Testes (Postman - Tests):

```JavaScript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Validação de limite clínico máximo ativada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.include("entre 10 e 30 minutos");
});
```

## 4. Relatório de Execução de Testes de API (Evidências)

Ambiente: Local (localhost / Banco Neon)

Data de execução: 15/06/2026

Resultados por Caso de Teste

CT01 (Borda Inválida - 9 min): Expected 400 | Obtained 400 | Status: APROVADO 

CT02 (Borda Válida - 10 min): Expected 200 | Obtained 200 | Status: APROVADO 

CT03 (Borda Válida - 30 min): Expected 200 | Obtained 200 | Status: APROVADO 

CT04 (Borda Inválida - 31 min): Expected 400 | Obtained 400 | Status: APROVADO 



