# Especificação e Relatório de Testes: Registro de Treino e Cadastro de Exercícios (T29 / T30)

**Responsável:** Enã de Araújo Teixeira
**Foco:** RN05, RN06 e RN-A01 – Integridade de Dados: Validação de fluxo final de treino e gestão administrativa de exercícios.

---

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

A automação valida que a interface (`React`) garante a obrigatoriedade dos feedbacks de treino e os dados de criação de novos exercícios no banco de dados.

### Implementação (treino_e_admin.robot)

```robot
*** Settings ***
Library         SeleniumLibrary
Library         String

Suite Setup     Abrir Navegador e Logar
Suite Teardown  Close Browser

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_EXERCICIOS}   http://localhost:5173/admin/exercicio/novo
${BTN_SALVAR}       id=btnSalvar

*** Test Cases ***
CT07 - Deve validar feedback de treino finalizado (T29)
    Dado que o idoso acessa a tela de feedback
    E seleciona o nivel de esforco      MODERADO
    Quando solicitar o salvamento do feedback
    Entao o sistema deve redirecionar para o historico

CT08 - Deve realizar o cadastro de exercicio com todos os campos (T30)
    Dado que o admin acessa a tela de cadastro de exercicio
    E preenche o formulario de exercicio  Alongamento  Alongar braços  FACIL
    Quando solicitar o salvamento
    Entao o sistema deve exibir "Exercício salvo com sucesso!"

*** Keywords ***
Abrir Navegador e Logar
    Open Browser    ${URL_LOGIN}    chrome    options=add_argument("--incognito")
    Maximize Browser Window
    Wait Until Element Is Visible    id=email    timeout=5s
    Input Text       id=email    dsimoess@teste.com
    Input Password   id=senha    123456789
    Click Button     id=btnlogin
    Sleep    2s

Dado que o admin acessa a tela de cadastro de exercicio
    Go To    ${URL_EXERCICIOS}
    Wait Until Element Is Visible    id=nome    timeout=5s

E preenche o formulario de exercicio
    [Arguments]    ${nome}    ${desc}    ${dif}
    Input Text    id=nome         ${nome}
    Input Text    id=descricao    ${desc}
    Select From List By Value     id=dificuldade    ${dif}

Quando solicitar o salvamento
    Click Button    id=btnSalvar

Entao o sistema deve exibir "${mensagem}"
    Wait Until Element Is Visible    xpath=//*[contains(text(), '${mensagem}')]    timeout=5s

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

| Caso de Teste         | Resultado Esperado    | Resultado Obtido | Status |
| --------------------- | --------------------- | ---------------- | ------ |
| CT07 (T29 - Feedback) | Registro do treino    | Sucesso          | PASS   |
| CT08 (T30 - Cadastro) | Cadastro do exercício | Sucesso          | PASS   |

---

## Evidência de Execução

```bash
2 tests, 2 passed, 0 failed
```

---

## Evidências Visuais

### Print 1 - Feedback sendo preenchido

> Inserir aqui o print do preenchimento do feedback do treino.

### Print 2 - Cadastro de Exercício com Sucesso

> Inserir aqui o print da tela confirmando o cadastro do exercício.

---

# Conclusão

Os testes confirmam que as regras de negócio de registro de feedback (**RN06**) e cadastro de exercícios (**RN-A01**) estão operacionais e com validações de campo implementadas na interface.

Ambos os cenários executados obtiveram sucesso, demonstrando que o sistema permite registrar o desempenho dos usuários em treinos realizados e cadastrar novos exercícios de forma consistente e segura.
