# Especificação e Relatório de Testes: Limite Mínimo e Obrigatoriedade de Exercícios (T17 / T18)

**Responsável:** Enã de Araújo Teixeira
**Foco:** RN-A02 – Integridade da Composição de Rotinas: Validação da lista de exercícios vinculados.

---
Testes de Interface de Usuários: https://github.com/endyyxs/Vida-Ativa/tree/main/frontend/tests
## 1. Modelagem de Teste de API - Partição de Equivalência (PE)

Endpoint: `POST /API/rotinas`

### Partições e Fronteiras de Limite
A regra de negócio exige que uma rotina seja composta por, no mínimo, um exercício. A ausência de exercícios (lista vazia) resulta em falha de validação e integridade.

| ID Borda | Tipo de Partição | Valor Avaliado (exerciciosIds) | Resultado Esperado |
| :---: | :--- | :--- | :--- |
| **PE-05** | Partição Válida (Mínimo) | `["ID_EXERCICIO_01"]` | Sucesso (201) |
| **PE-06** | Partição Inválida (Vazio) | `[]` (Lista Vazia) | Erro (400) |

---

## 2. Teste de Interface (Robot Framework)

A automação valida que a interface (`React`) bloqueia a submissão de rotinas com a lista de exercícios vazia, exibindo a mensagem de erro específica para o usuário.

### Implementação (limite_exercicios.robot)

```robot
*** Settings ***
Library         SeleniumLibrary
Library         String

Suite Setup     Abrir Navegador e Logar
Suite Teardown  Close Browser

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_ROTINA}       http://localhost:5173/admin/rotina/nova
${BTN_SALVAR}       id=btnSalvar
${INPUT_NOME}       id=nomeRotina
${INPUT_DURACAO}    id=duracao

*** Test Cases ***
CT05 - Deve permitir salvar rotina com pelo menos um exercicio (T17)
    Dado que o administrador acessa a tela de nova rotina
    E informa o nome da rotina            Treino Minimo
    E informa a duracao total da rotina   15
    E seleciona o primeiro exercicio da lista
    Quando solicitar o salvamento da rotina
    Entao o sistema deve redirecionar para a listagem

CT06 - Deve reter o salvamento se nenhum exercicio for selecionado (T18)
    Dado que o administrador acessa a tela de nova rotina
    E informa o nome da rotina            Treino Vazio
    E informa a duracao total da rotina   15
    # Não selecionamos nenhum checkbox
    Quando solicitar o salvamento da rotina
    Entao a interface deve mostrar o alerta de erro "Uma rotina precisa ter pelo menos um exercício vinculado"

*** Keywords ***
Abrir Navegador e Logar
    Open Browser    ${URL_LOGIN}    chrome    options=add_argument("--incognito")
    Maximize Browser Window
    Wait Until Element Is Visible    id=email    timeout=10s
    Input Text       id=email    dsimoess@teste.com
    Input Password   id=senha    123456789
    Click Button     id=btnlogin
    # Aguarda o redirecionamento (o React precisa processar a entrada)
    Wait Until Element Is Visible    id=nomeApp    timeout=10s

Dado que o administrador acessa a tela de nova rotina
    # Em vez de Go To, vamos clicar nos elementos do menu (como um usuário real faria)
    Wait Until Element Is Visible    id=rotina    timeout=10s
    Click Element                    id=rotina
    Wait Until Element Is Visible    id=btnRotina    timeout=10s
    Click Element                    id=btnRotina
    # Agora que clicamos e navegamos internamente, verificamos se carregou
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s

E informa o nome da rotina
    [Arguments]    ${nome}
    Input Text     ${INPUT_NOME}    ${nome}

E informa a duracao total da rotina
    [Arguments]    ${duracao}
    Input Text     ${INPUT_DURACAO}    ${duracao}

E seleciona o primeiro exercicio da lista
    Wait Until Element Is Visible    id=ArrayExercicio    timeout=10s
    Click Element                    xpath=(//input[@id='ArrayExercicio'])[1]

Quando solicitar o salvamento da rotina
    Click Button    ${BTN_SALVAR}

Entao o sistema deve redirecionar para a listagem
    # Aumentei o timeout para garantir que a transição ocorra
    Wait Until Location Is    http://localhost:5173/admin/rotinas    timeout=10s

Entao a interface deve mostrar o alerta de erro "${mensagem}"
    # Verifica se a mensagem aparece na tela
    Wait Until Element Is Visible    xpath=//*[contains(text(), '${mensagem}')]    timeout=10s
    Location Should Be        ${URL_ROTINA}


```
## 3. Implementação no Postman

## Headers

```http
Content-Type: application/json
```

---

## Caso de Teste T17 (Sucesso - Lista com 1 Item)

**Método:** `POST`
**URL:** `http://localhost:3000/API/rotinas`

### Body (Request)

```json
{
  "nome": "Treino Minimo",
  "duracao_total": 15,
  "exerciciosIds": [
    "d05c7856-edeb-4c0a-be7c-e6eb96c28ce8"
  ]
}
```

---

## Caso de Teste T18 (Falha - Lista Vazia)

**Método:** `POST`
**URL:** `http://localhost:3000/API/rotinas`

### Body (Request)

```json
{
  "nome": "Treino Vazio",
  "duracao_total": 15,
  "exerciciosIds": []
}
```

---

# 4. Relatório de Execução (Evidências)

**Data de Execução:** 18/06/2026

## Resultados por Caso de Teste (Interface)

| Caso de Teste       | Resultado Esperado  | Resultado Obtido | Status |
| ------------------- | ------------------- | ---------------- | ------ |
| CT05 (Mínimo 1 Ex.) | Sucesso no cadastro | Rotina criada    | PASS   |
| CT06 (0 Ex.)        | Mensagem de erro    | Alerta exibido   | PASS   |

---

## Evidência de Execução

```bash
2 tests, 2 passed, 0 failed
```

### Evidência Visual

<img width="604" height="129" alt="image" src="https://github.com/user-attachments/assets/31e6a379-4014-4494-94c4-4277cdd72409" />

---

# Conclusão

O sistema validou corretamente a integridade da composição de rotinas.

O teste **CT06** confirmou que a interface impede a submissão de rotinas sem exercícios, protegendo a base de dados contra inconsistências lógicas.
