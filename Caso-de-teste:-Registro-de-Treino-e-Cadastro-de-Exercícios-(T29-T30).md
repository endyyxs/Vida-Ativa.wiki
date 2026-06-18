# Especificação e Relatório de Testes: Registro de Treino e Cadastro de Exercícios (T29 / T30)

**Responsável:** Enã de Araújo Teixeira
**Data:** 18/06/2026
**Objetivo:** Validação funcional e integridade de dados (Backend e Frontend) dos fluxos críticos de usuários (Idosos e Administradores).

---
Testes de Interface de Usuários: https://github.com/endyyxs/Vida-Ativa/tree/main/frontend/tests
## 1. Modelagem de Teste de API - Partição de Equivalência (PE)

Endpoints: `POST /API/usuarios/:id/historico` e `POST /API/exercicios`

### Partições e Fronteiras de Limite
A regra de negócio exige que o registro de treino seja completo (com avaliação de dificuldade) e que o cadastro de exercícios administrativos possua dados obrigatórios (Nome, Descrição e Dificuldade).

| ID | Cenário | Partição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **PE-07** | T29 - Treino Completo | Valido (Avaliado) | Sucesso (201) |
| **PE-08** | T29 - Treino Incompleto | Inválido (Feedback ausente) | Erro (400) |
| **PE-09** | T30 - Cadastro Admin | Válido (Completo) | Sucesso (201) |
| **PE-10** | T30 - Cadastro Admin | Inválido (Sem Dificuldade) | Erro (400) |

---

## 2. Teste de Interface (Robot Framework)

A automação utiliza dois scripts distintos para respeitar as permissões de acesso do sistema (RBAC), garantindo que as jornadas de Idoso e Administrador sejam validadas separadamente sem conflitos de sessão.

### 2.1. Script de Idoso (`testes_idoso.robot`)
Valida o fluxo de conclusão de treino e registro de feedback.

```robot
*** Settings ***
Library         SeleniumLibrary
Library         String

Suite Setup     Abrir Navegador e Logar Idoso
Suite Teardown  Close Browser

*** Variables ***
${URL_LOGIN}        http://localhost:5173/

*** Test Cases ***
CT07 - Deve validar feedback de treino finalizado (T29)
    Dado que o idoso acessa a dashboard
    E inicia e conclui um treino
    E seleciona o nivel de esforco      MODERADO
    Quando solicitar o salvamento do feedback
    Entao o sistema deve redirecionar para o historico

*** Keywords ***
Abrir Navegador e Logar Idoso
    Open Browser    ${URL_LOGIN}    chrome    options=add_argument("--incognito")
    Maximize Browser Window
    Wait Until Element Is Visible    id=email    timeout=10s
    Input Text       id=email    eminem@gmail.com
    Input Password   id=senha    123456
    Click Button     id=btnlogin
    Wait Until Element Is Visible    id=nomeApp    timeout=20s

Dado que o idoso acessa a dashboard
    Wait Until Page Contains    Painel Vida Ativa    timeout=10s

E inicia e conclui um treino
    Wait Until Keyword Succeeds    10x    1s    Click Element    xpath=//*[contains(text(), 'Ver Exercícios')]
    Wait Until Keyword Succeeds    10x    1s    Click Element    xpath=//*[contains(text(), 'Iniciar Este Treino Agora')]
    Wait Until Keyword Succeeds    10x    1s    Click Element    xpath=//button[contains(text(), 'Concluir Treino')]

E seleciona o nivel de esforco
    [Arguments]    ${esforco}
    Wait Until Element Is Visible    id=feedback    timeout=10s
    Select From List By Value    id=feedback    ${esforco}

Quando solicitar o salvamento do feedback
    Click Element    xpath=//*[contains(text(), 'Salvar e Finalizar Treino')]
    Handle Alert     ACCEPT

Entao o sistema deve redirecionar para o historico
    Wait Until Location Contains    /historico    timeout=10s
```

### 2.2. Script de Administrador (`testes_admin.robot`)
Valida o acesso administrativo e o cadastro de novos itens.

```robot
*** Settings ***
Library         SeleniumLibrary
Library         String

Suite Setup     Abrir Navegador e Logar Admin
Suite Teardown  Close Browser

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_EXERCICIOS}   http://localhost:5173/admin/exercicios
${BTN_SALVAR}       id=btnSalvar

*** Test Cases ***
CT08 - Deve realizar o cadastro de exercicio com todos os campos (T30)
    Dado que o admin acessa a tela de cadastro de exercicio
    E preenche o formulario de exercicio  Alongamento  Alongar bracos  FACIL
    Quando solicitar o salvamento
    Entao o sistema deve exibir "Exercício salvo com sucesso!"

*** Keywords ***
Abrir Navegador e Logar Admin
    Open Browser    ${URL_LOGIN}    chrome    options=add_argument("--incognito")
    Maximize Browser Window
    Wait Until Element Is Visible    id=email    timeout=10s
    Input Text       id=email    kend@gmail.com
    Input Password   id=senha    123456
    Click Button     id=btnlogin
    Wait Until Element Is Visible    id=nomeApp    timeout=20s

Dado que o admin acessa a tela de cadastro de exercicio
    Go To    ${URL_EXERCICIOS}
    Wait Until Element Is Visible    id=btnExercicio    timeout=20s
    Click Element    id=btnExercicio
    Wait Until Element Is Visible    id=nome    timeout=20s

E preenche o formulario de exercicio
    [Arguments]    ${nome}    ${desc}    ${dif}
    Input Text    id=nome         ${nome}
    Input Text    id=descricao    ${desc}
    Select From List By Value     id=dificuldade    ${dif}

Quando solicitar o salvamento
    Click Button    ${BTN_SALVAR}

Entao o sistema deve exibir "${mensagem}"
    Wait Until Element Is Visible    xpath=//*[contains(text(), '${mensagem}')]    timeout=10s
```

# 3. Implementação no Postman

## Headers

```http
Content-Type: application/json
```

---

## Caso de Teste T29 (Registro de Treino)

**Método:** `POST`
**URL:** `http://localhost:3000/API/usuarios/:id/historico`

### Body (Request)

```json
{
  "rotina_id": "uuid-rotina-exemplo",
  "esforco": "MODERADO"
}
```

---

## Caso de Teste T30 (Cadastro de Exercício)

**Método:** `POST`
**URL:** `http://localhost:3000/API/exercicios`

### Body (Request)

```json
{
  "nome": "Alongamento Cervical",
  "descricao": "Girar o pescoço suavemente",
  "dificuldade": "FACIL"
}
```

---

# 4. Relatório de Execução (Evidências)

**Data de Execução:** 18/06/2026

## Resultados por Caso de Teste

| Caso de Teste | Resultado Esperado    | Resultado Obtido | Status |
| ------------- | --------------------- | ---------------- | ------ |
| CT07 (T29)    | Registro de feedback  | Sucesso          | PASS   |
| CT08 (T30)    | Cadastro de exercício | Sucesso          | PASS   |

---

## Evidência de Execução

<img width="570" height="342" alt="image" src="https://github.com/user-attachments/assets/29071d79-afe3-440e-96fc-184e8772925b" />


```bash
2 tests, 2 passed, 0 failed
```

---

# Conclusão

Os testes confirmam que as regras de negócio de registro de feedback (**RN06**) e cadastro de exercícios (**RN-A01**) estão operacionais e com validações de campo implementadas na interface e no backend.
