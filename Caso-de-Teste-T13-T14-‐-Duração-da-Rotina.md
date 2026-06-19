# Especificação e Relatório de Testes: Limite Inferior de Duração da Rotina (T13/T14)

Responsável: Brenda Leal

Foco: RN04 e RN-A02 – Limite de 10 a 30 minutos.

---

## 1. Modelagem de Teste de API - Análise de Valor Limite (BVA)

Endpoint:

```text
POST /api/rotinas
```

### Valores Limite - Campo Duração da Rotina

|  Índice | Descrição               | Valores      | Caso de Teste | Resultado Esperado       |
| :-----: | :---------------------- | :--------- | :------------ | :----------------------- |
| **P1** | Limite inferior válido  | 10 minutos | 10            | Rotina salva com sucesso |
| **P2** | Abaixo do limite mínimo | 9 minutos  | 9             | Registro recusado        |

### Casos de Teste

CT01 - Valor Limite Inferior Válido

```json
{
  "nome": "Rotina Teste T13",
  "duracao_total": 10,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [
    "b15fd506-320b-4a3e-85dd-014915eaae49"
    ]
}
```

Resultado esperado: O sistema permite salvar.

---

CT02 - Valor abaixo do limite mínimo

```json
{
  "nome": "Rotina Teste T13",
  "duracao_total": 9,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [
    "b15fd506-320b-4a3e-85dd-014915eaae49"
    ]
}
```

Resultado esperado: Registro recusado.

---

## 2. Documentação da API

### Endpoint

```text
POST /api/rotinas
```

### Descrição

Responsável por cadastrar uma nova rotina de exercícios. A duração total da rotina deve respeitar o limite mínimo de 10 minutos e máximo de 30 minutos.

## Requisição

### Headers

Content-Type: application/json

### Body

```json
{
  "nome": "Rotina Teste T13",
  "duracao_total": 10,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [
    "b15fd506-320b-4a3e-85dd-014915eaae49"
    ]
}
```

## Respostas

### 201 - Rotina cadastrada com sucesso

```json
{ 
   "mensagem": "Rotina criada com sucesso!", 
   "rotina": { 
   "id": "d74f44ce-a629-4d98-aa78-16466378f307", 
   "nome": "Rotina Teste T13", 
   "duracao_total": 10, 
   "perfil_alvo": "SEDENTARIO", 
   "data_criacao": "2026-06-19T00:44:06.623Z" } 
}
```

### 400 - Duração inválida

```json
{
   "error": "Por segurança clínica, a duração da rotina deve ser entre 10 e 30 minutos."
}
```

---

## 3. Implementação no Postman

### Endpoint

POST http://localhost:3000/api/rotinas

## Configuração padrão da requisição

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 — Duração mínima válida

### Body (Request)

```json
{
  "nome": "Rotina Teste T13",
  "duracao_total": 10,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [
    "b15fd506-320b-4a3e-85dd-014915eaae49"
    ]
}
```

### Resultado Esperado

201 - Rotina cadastrada com sucesso

### Testes (Postman - Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Rotina criada com sucesso!");
});
});
```

---

## Caso de Teste 02 — Duração abaixo do limite

### Body (Request)

```json
{
  "nome": "Rotina Teste T13",
  "duracao_total": 9,
  "perfil_alvo": "SEDENTARIO",
  "exerciciosIds": [
    "b15fd506-320b-4a3e-85dd-014915eaae49"
    ]
}
```

### Resultado Esperado

400 - Duração inválida

### Testes (Postman - Tests)

```json
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de duração inválida", function () {
    const json = pm.response.json();
    pm.expect(json.error).to.eql(
        "Por segurança clínica, a duração da rotina deve ser entre 10 e 30 minutos."
    );
});
```

---

## 4. Relatório de Execução de Testes — Limite Inferior de Duração da Rotina (RN04 e RN-A02)

### Endpoint testado

```text
POST /api/rotinas
```

## Ambiente de testes

* Ferramenta: Postman
* Ambiente: Localhost
* Base URL: http://localhost:5173
* Data de execução: 18/06/2026

## Casos de Teste e Evidências

### CT01 - Duração mínima válida (10 minutos)

Resultado esperado: 201 - Rotina cadastrada com sucesso

Resultado obtido: 201 - Rotina cadastrada com sucesso

Status: Aprovado

#### Evidência

```json
{ 
   "mensagem": "Rotina criada com sucesso!", 
   "rotina": { 
   "id": "d74f44ce-a629-4d98-aa78-16466378f307", 
   "nome": "Rotina Teste T13", 
   "duracao_total": 10, 
   "perfil_alvo": "SEDENTARIO", 
   "data_criacao": "2026-06-19T00:44:06.623Z" } 
}
```

### CT02 — Duração abaixo do limite (9 minutos)

Resultado esperado: 400 — Duração inválida

Resultado obtido: 400 — Duração inválida

Status: Aprovado

#### Evidência

```json
{
  "error": "Por segurança clínica, a duração da rotina deve ser entre 10 e 30 minutos."
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 2         | 0          |

---

# Modelagem de Teste Web — Tabela de Decisão

## Interface

Tela: Cadastro de Rotina

---

### Tabela de Decisão

| Condição / Regra          | CT01         | CT02              |
| ------------------------- | ------------ | ----------------- |
| R1 - Duração ≥ 10 minutos | S            | N                 |
| Resultado esperado        | Rotina salva | Registro recusado |

---

## 1. Implementação dos testes (Robot Framework)

### Casos de Teste Derivados da Tabela de Decisão

### CT01 — Duração mínima válida

| Campo         | Valor      |
| ------------- | ---------- |
| Duração Total | 10 minutos |

Resultado esperado:

Rotina cadastrada com sucesso.

---

### CT02 — Duração abaixo do limite

| Campo         | Valor     |
| ------------- | --------- |
| Duração Total | 9 minutos |

Resultado esperado:

Registro recusado.

---

### Implementação Robot Framework com SeleniumLibrary

Suite de Teste - duracao_rotina.robot

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}       http://localhost:5173/rotinas
${BROWSER}   chrome

*** Test Cases ***
CT01 - Duração mínima válida

    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

    Input Text    id=duracao    10

    Click Button    Salvar

    Sleep    2s

    Close Browser
```

### Execução dos Testes

```text
robot duracao_rotina.robot
```

## Resultados da Execução

### Ambiente de Testes

Comando de execução utilizado:

```text
robot duracao_rotina.robot
```

| Item             | Valor                         |
| ---------------- | ----------------------------- |
| Ferramenta       | Robot Framework               |
| Biblioteca       | SeleniumLibrary               |
| Navegador        | Google Chrome                 |
| Ambiente         | Localhost                     |
| URL              | http://localhost:5173/rotinas |
| Data de execução | 18/06/2026                    |

### Evidências dos Casos de Teste

<img width="491" height="134" alt="image" src="https://github.com/user-attachments/assets/9c48027c-6dc0-475e-b20b-c1a5227a5cef" />

| Arquivo     | Descrição                               | Link              |
| ----------- | --------------------------------------- | ----------------- |
| report.html | Resumo executivo da execução dos testes | [Abrir report.html](https://github.com/endyyxs/Vida-Ativa/blob/main/frontend/tests/T3_Duracaotreino/report.html) |
| log.html    | Log detalhado da execução dos testes    | [Abrir log.html](https://github.com/endyyxs/Vida-Ativa/blob/main/frontend/tests/T3_Duracaotreino/log.html)    |
| output.xml  | Resultado bruto da execução dos testes  | [Abrir output.xml](https://github.com/endyyxs/Vida-Ativa/blob/main/frontend/tests/T3_Duracaotreino/output.xml)  |

### Comando de execução utilizado

`robot duracao_rotina.robot`

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1           | 0         | 1          |

### Conclusão
A suíte de testes do Limite Inferior de Duração da Rotina (T13/T14) permitiu validar parcialmente as regras RN04 e RN-A02. O sistema aceitou corretamente uma rotina com duração de 10 minutos, comprovando o funcionamento do limite inferior estabelecido pela regra de negócio. Também foi observada a rejeição de valores inferiores ao mínimo permitido, retornando mensagem de erro adequada. Entretanto, nem todos os cenários planejados foram aprovados durante a execução dos testes, impedindo a homologação completa da funcionalidade. 
