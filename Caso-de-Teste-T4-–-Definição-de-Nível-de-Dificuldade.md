# Especificação e Relatório de Testes: Nível de Dificuldade (T4)

**Responsável:** Henrique Medeiros  
**Foco:** T4 — Definição de Nível de Dificuldade no Cadastro de Exercícios.  
**Regra de Negócio:** O nível de dificuldade é um atributo obrigatório do exercício. O campo usa um `<select>` com valores fixos do ENUM [FACIL, MODERADO, DIFICIL], garantindo que nenhum valor inválido seja enviado pela interface.

---

# 1. Modelagem de Teste de API — Particionamento de Equivalência (EP)

**Endpoint:** POST /api/exercicios

## Partições de Equivalência

| ID | Campo | Válido | Inválido |
|---|---|---|---|
| P1 | Nome / Descrição | Strings válidas | Vazio ou nulo |
| P2 | Dificuldade | FACIL, MODERADO, DIFICIL | Valores fora do ENUM |

---

## Casos de Teste — API

### CT01 — Cadastro válido (FACIL)
```json
{
  "nome": "Alongamento Cervical",
  "descricao": "Movimento lento e suave do pescoço.",
  "dificuldade": "FACIL",
  "contraindicacoes": "Nenhuma",
  "video_url": "https://www.youtube.com/watch?v=dHeSk0hCYnI"
}
```
**Resultado:** 201 Created

---

### CT02 — Cadastro válido (MODERADO)
```json
{
  "nome": "Caminhada Rápida",
  "descricao": "Caminhar em ritmo acelerado.",
  "dificuldade": "MODERADO",
  "contraindicacoes": "Problemas cardíacos",
  "video_url": ""
}
```
**Resultado:** 201 Created

---

### CT03 — Cadastro válido (DIFICIL)
```json
{
  "nome": "Agachamento com Peso",
  "descricao": "Execução com halteres leves.",
  "dificuldade": "DIFICIL",
  "contraindicacoes": "Joelho",
  "video_url": ""
}
```
**Resultado:** 201 Created

---

### CT04 — Nome em branco
```json
{
  "nome": "",
  "descricao": "Exercício válido",
  "dificuldade": "FACIL"
}
```
**Resultado:** 400 Bad Request

---

### CT05 — Descrição em branco
```json
{
  "nome": "Exercício",
  "descricao": "",
  "dificuldade": "MODERADO"
}
```
**Resultado:** 400 Bad Request

---

### CT06 — Dificuldade inválida
```json
{
  "nome": "Supino Reto",
  "descricao": "Execução controlada",
  "dificuldade": "EXTREMAMENTE_DIFICIL"
}
```
**Resultado:** 400 Bad Request

---

# 2. Documentação da API

**Endpoint:** POST /api/exercicios  
**Descrição:** Cadastro de exercícios com validação de campos obrigatórios e ENUM de dificuldade.

---

## Respostas

### 201 — Sucesso
```json
{
  "mensagem": "Exercício cadastrado com sucesso",
  "exercicio": {
    "nome": "Alongamento Cervical",
    "dificuldade": "FACIL"
  }
}
```

### 400 — Erro
```json
{
  "error": "Campo obrigatório ou valor inválido"
}
```

---

# 3. Testes de Interface — Robot Framework

A interface impede valores inválidos via `<select>` e valida obrigatoriedade dos campos.

---

## Tabela de Decisão

| Nome | Descrição | Dificuldade | Resultado |
|---|---|---|---|
| Preenchido | Preenchido | FACIL | Sucesso |
| Vazio | Preenchido | FACIL | Bloqueado |
| Preenchido | Vazio | MODERADO | Bloqueado |

---

## Implementação (Robot Framework)

```robot
*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL_LOGIN}     http://localhost:5173/
${URL_CADASTRO}  http://localhost:5173/admin/exercicio/novo

*** Test Cases ***
CT01 - Cadastro válido
    Acessar cadastro
    Preencher formulário
    Submeter
    Verificar redirecionamento

CT02 - Nome vazio
    Acessar cadastro
    Preencher com nome vazio
    Submeter
    Verificar permanência na página
```

---

## Keywords

```robot
Acessar cadastro
    Open Browser    ${URL_LOGIN}    chrome
    Maximize Browser Window
```

---

# 4. Execução dos Testes

| Ferramenta | Robot Framework |
|---|---|
| Ambiente | Localhost |
| Navegador | Chrome |

---

## Evidências

| Caso | Resultado |
|---|---|
| CT01 | Aprovado |
| CT02 | Aprovado |
| CT03 | Aprovado |

---

# 5. Observação de Bug

Erro de digitação no controller:

```
diculdade → dificuldade
```

Impacto: valores podem ser ignorados e substituídos por default FACIL.