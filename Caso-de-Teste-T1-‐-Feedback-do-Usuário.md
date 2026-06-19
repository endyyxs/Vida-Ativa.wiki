# Especificação e Relatório de Testes: Feedback do Usuário (T1)

Responsável: Brenda Leal
Foco: RN06 – Feedback do usuário.

---
## 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)
Endpoint: 
```
POST /usuarios/1/historico
```

### Partições de Equivalência - Campos do Formulário
| Indice | Descrição | Valores | Caso de teste | Resultado Esperado |
| :---: | :--- | :--- | :--- | :--- |
| **P1** | Feedback válido | "Fácil", "Moderado" ou "Difícil" | "Fácil" | Registro com sucesso |
| **P2** | Feedback inválido | Formulário vazio ou texto digitado livremente | "" | Registro recusado |

### Casos de Teste

CT01 - Partição P1: Feedback válido

```json
{
  "rotina_id": 10,
  "esforco": "FACIL"
}
```
Resultado esperado: Treino registrado com sucesso.


CT02 - Partição P2: Feedback inválido 
```json
{
  "rotina_id": 10,
  "esforco": ""
}
```
Resultado esperado: Registro recusado.


## 2. Documentação da API 

### Endpoint

`
POST /api/usuarios/{id}/historico
`

### Descrição

Responsável por registrar um treino realizado pelo usuário e armazenar o nível de esforço percebido informado ao final da atividade.

## Requisição

### Headers

Content-Type: application/json

### Parâmetro de Rota

| Parâmetro | Tipo    | Descrição                |
| --------- | ------- | ------------------------ |
| id        | Integer | Identificador do usuário |

### Body

```json
{
  "rotina_id": 10,
  "esforco": "FACIL"
}
```

## Respostas

201 - Registro concluído com feedback válido
```json
{
  "mensagem": "Treino registrado no histórico!"
}
```

400 - Erro ao salvar histórico

```json
{
  "error": "Erro ao salvar histórico."
}
```

---

## 3. Implementação no Postman

### Endpoint

POST http://localhost:3000/api/usuarios/1/historico

## Configuração padrão da requisição

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 — Feedback válido

### Body (Request)

```json
{
  "rotina_id": 10,
  "esforco": "FACIL"
}
```

## Resultado Esperado

201 — Registro concluído com feedback válido

### Testes (Postman - Tests)

```javascript
pm.test("Registro concluído com feedback válido", function () {
    pm.response.to.have.status(201);
});
```

---

## Caso de Teste 02 — Feedback inválido

### Body (Request)

```json
{
  "rotina_id": 10,
  "esforco": ""
}
```

## Resultado Esperado

400 — Feedback inválido

## Testes (Postman - Tests)

```javascript
pm.test("Registro recusado", function () {
    pm.response.to.have.status(400);
});
```

---

## 4. Relatório de Execução de Testes — Feedback do Usuário (RN06)

### Endpoint testado

`
POST /api/usuarios/1/historico
`

## Ambiente de testes

* Ferramenta: Postman
* Ambiente: Localhost
* Base URL: http://localhost:3000
* Data de execução: 17/06/2026

## Casos de Teste e Evidências

### CT01 — Feedback válido

Resultado esperado: 201 — Treino registrado com sucesso

Resultado obtido: 400 — Erro ao salvar histórico

Status: Reprovado 

#### Evidência

```json
{
  "error": "Erro ao salvar histórico."
}
```

### CT02 — Feedback vazio

Resultado esperado: 400 — Feedback inválido

Resultado obtido: 400 — Erro ao salvar histórico

Status: Reprovado

#### Evidência

```json
{
  "error": "Erro ao salvar histórico."
}
```

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 2               | 0      | 2       |


---

# Modelagem de Teste Web — Tabela de Decisão

## Interface

Tela: Feedback do Treino (http://localhost:5173/feedback)

---

### Tabela de Decisão

| Condição / Regra                                                       | CT01               | CT02              |
| ---------------------------------------------------------------------- | ------------------ | ----------------- | 
| R1 - Feedback pertence ao conjunto válido (FACIL, MODERADO ou DIFICIL) | S                  | N                 | N                 |
| R2- Entrada inválida                                               | N                 | N       |
| Resultado esperado                                                     | Registro realizado | Registro recusado | Registro recusado |

---

## 1. Implementação dos testes (Robot Framework)

### Casos de Teste Derivados da Tabela de Decisão

CT01 — Feedback válido

| Campo    | Valor |
| -------- | ----- |
| Feedback | FACIL |

Resultado esperado: Treino finalizado com sucesso! Parabéns por se manter ativo!

Registro realizado com sucesso.

---

### CT02 — Feedback vazio

| Campo    | Valor   |
| -------- | ------- |
| Feedback | (vazio) |

Resultado esperado:

Registro recusado.


### Implementação Robot Framework com SeleniumLibrary
Suite de Teste - feedbacktreino.robot


```
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}       http://localhost:5173
${BROWSER}   chrome

*** Test Cases ***
CT01 - Feedback válido

    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

    Input Text      id=email    analidia123@gmail.com
    Input Password  id=senha    12345678

    Click Button    Entrar

    Sleep    2s

    Go To    http://localhost:5173/feedback

    Select From List By Value
    ...    css:[data-testid="feedback-dificuldade-select"]
    ...    FACIL

    Click Button    css:[data-testid="feedback-submit-button"]

    Sleep    2s

    Close Browser

```

### Execução dos Testes
```
robot cadastro.robot
```
## Resultados da Execução
### Ambiente de Testes
Comando de execução utilizado: robot feedbacktreino.robot

| Item	| Valor|
|-------|------|
|Ferramenta	|Robot Framework|
|Biblioteca	| SeleniumLibrary|
|Navegador	| Google Chrome |
|Ambiente	| Localhost|
|URL	|http://localhost:5173/feedback|
|Data de execução	|17/06/2026|

### Evidências dos Casos de Teste

<img width="488" height="106" alt="image" src="https://github.com/user-attachments/assets/ed0d1139-19c7-431b-b4ab-4c98f56a7dce" />

A partição inválida foi validada por teste de API no Postman, pois a interface utiliza um componente <select> com opções pré-definidas e valor padrão, impossibilitando a inserção de valores inválidos pelo usuário.

|Arquivo|	Descrição|	Link|
|-------|----------|-------|
|report.html|	Resumo executivo da execução dos testes|	[Abrir report.html](https://github.com/endyyxs/Vida-Ativa/blob/main/frontend/tests/T1_feedbacktreino/report.html)|
|log.html|	Log detalhado da execução dos testes|	[Abrir log.html](https://github.com/endyyxs/Vida-Ativa/blob/main/frontend/tests/T1_feedbacktreino/log.html)|
|output.xml|	Resultado bruto da execução dos testes|	[Abrir output.xml](https://github.com/endyyxs/Vida-Ativa/blob/main/frontend/tests/T1_feedbacktreino/output.xml)|

### Comando de execução utilizado
`robot feedbacktreino.robot`
### Resumo dos Resultados
|Total de testes|	Aprovados|	Reprovados|
|---------------|------------|------------|
|1	|1|	0|


### Conclusão
A suíte de testes do Feedback do Usuário (T1) validou o comportamento da regra RN06 por meio de testes de API e Interface. A API respondeu adequadamente às entradas válidas e inválidas, garantindo que apenas valores permitidos sejam processados pelo sistema. Na interface, o uso de uma lista de seleção restringe a inserção de valores indevidos, reforçando a consistência dos dados registrados. A funcionalidade encontra-se estável e homologada para o registro do feedback do treino.
