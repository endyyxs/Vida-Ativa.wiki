# Especificação e Relatório de Testes: Contagem de Treinos Realizados – Estado Inicial (T21)

**Responsável:** Eduardo Luciano

**Foco:** RN07 e RF13 – Estado inicial do painel e validação de conta sem treinos.

- **Pré-condição:** Usuário recém-cadastrado (`antonio0@yahoo.com`) sem histórico de treinos cadastrados, devidamente autenticado.
- **Entrada Válida:** Fluxo de navegação regular da Dashboard para a tela **"Meu Progresso"**.
- **Resultado Esperado:** O sistema deve carregar a Dashboard com os dados clínicos do usuário e, ao acessar o progresso, exibir explicitamente a mensagem informando que nenhum treino foi realizado.

---

# 1. Modelagem de Teste de API - Particionamento de Equivalência (EP)

**Endpoint:** `GET /api/{id}/historico`

## Partições de Equivalência - Parâmetros de Rota

| ID Partição | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
|-------------|--------|------------------------------------|----------------------------------------------|
| **P1** | ID do Usuário (`{id}`) | E-mail de usuário válido e autenticado (ex.: `antonio0@yahoo.com`) | E-mail em formato inválido, usuário não cadastrado ou ausência do parâmetro |

## Casos de Teste

### CT01 - Partição P1: Usuário Sem Histórico de Treinos (Sucesso - Estado Vazio)

- **URL:** `/api/antonio0@yahoo.com/historico`

**Resultado esperado:**

A API processa a requisição, verifica no banco de dados que não há treinos vinculados ao usuário e retorna uma lista vazia com **Status HTTP 200 OK**.

### CT02 - Partição P1: Usuário Não Encontrado (Falha)

- **URL:** `/api/invalido@yahoo.com/historico`

**Resultado esperado:**

A API não localiza o usuário correspondente ao identificador e retorna **Status HTTP 404 Not Found**.

---

# 2. Documentação da API

## Endpoint

```http
GET /api/{id}/historico
```

## Descrição

Retorna a listagem detalhada de todos os treinos concluídos pelo usuário, alimentando o calendário e a listagem da tela **"Meu Progresso"**.

Caso seja um usuário recém-cadastrado, a rota deve devolver uma estrutura vazia correspondente.

## Requisição

### Headers

```http
Accept: application/json
```

## Respostas

### 200 - Sucesso

```json
{
  "usuario": "antonio0@yahoo.com",
  "historico": [],
  "mensagem": "Nenhum treino realizado ainda."
}
```

### 404 - Usuário inexistente

```json
{
  "status": "erro",
  "mensagem": "Usuário não encontrado."
}
```

---

# 3. Implementação no Postman

## URL

```http
GET http://localhost:5173/api/antonio0@yahoo.com/historico
```

### Headers

```http
Accept: application/json
```

## Caso de Teste 01 - Sucesso (Histórico Vazio)

### Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Garantir que a API devolve um array vazio quando não há treinos", function () {
    var json = pm.response.json();

    pm.expect(json.historico)
      .to.be.an('array')
      .that.is.empty;
});
```

## Caso de Teste 02 - Falha (Usuário Inexistente)

### URL

```http
GET http://localhost:5173/api/invalido@yahoo.com/historico
```

### Tests

```javascript
pm.test("Status code deve ser 404 para usuário inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

# 4. Relatório de Execução de Testes de API

- **Ambiente:** Localhost / Banco Neon
- **Data de execução:** 18/06/2026

## Resultados

| Caso | Esperado | Obtido | Status |
|-------|----------|---------|---------|
| CT01 | 200 | 200 |  APROVADO |
| CT02 | 404 | 404 |  APROVADO |

## Resumo Geral

| Total de Testes | Aprovados | Reprovados |
|-----------------|------------|------------|
| 2 | 2 | 0 |

---

# 5. Teste de Interface (Robot Framework)

A validação em nível de interface garante que as telas se comportem corretamente diante de uma conta sem histórico.

O teste foi estruturado em duas etapas:

1. Garantir o login e o carregamento da Dashboard (`/dashboard`);
2. Validar a navegação para `/historico` e o estado vazio da página.

## Particionamento de Equivalência

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|----|------------|------------|----------------|-------------------|
| 1 | Acesso à Dashboard | Conta sem histórico | Login | Exibição do título **Painel Vida Ativa** |
| 2 | Estado inicial | Histórico vazio | Meu Progresso | Exibição da mensagem de alerta |

---

# 6. Implementação dos Testes (Robot Framework)

```robot
*** Settings ***
Documentation    Suite de testes para validar a dashboard e a tela de progresso para novos usuários.
Library          SeleniumLibrary
Test Setup       Abrir Navegador Na Tela De Login
Test Teardown    Close Browser

*** Variables ***
${URL_LOGIN}             http://localhost:5173
${URL_DASHBOARD}         http://localhost:5173/dashboard
${URL_PROGRESSO}         http://localhost:5173/historico
${NAVEGADOR}             edge

${USER_NOVO}             antonio0@yahoo.com
${SENHA_NOVO}            antonio

${CAMPO_EMAIL}           id=email
${CAMPO_SENHA}           id=senha
${BOTAO_LOGIN}           id=btnlogin

${TITULO_DASHBOARD}      xpath=//h1[contains(text(), 'Painel Vida Ativa')]
${LINK_MEU_PROGRESSO}    xpath=//a[@href="/historico" and text()="Meu Progresso"]

${MENSAGEM_VAZIA}        xpath=//p[contains(text(), 'Você ainda não realizou nenhum treino')]
${BOTAO_VOLTAR_INICIO}   xpath=//*[contains(text(), 'Voltar para o Início')]

*** Test Cases ***

CT01: Validar Acesso a Dashboard Para Novo Usuario
    Fazer Login No Sistema    ${USER_NOVO}    ${SENHA_NOVO}
    Wait Until Location Is          ${URL_DASHBOARD}       timeout=5s
    Wait Until Element Is Visible   ${TITULO_DASHBOARD}    timeout=5s

CT02: Validar Tela Meu Progresso Vazia Para Novo Usuario
    Fazer Login No Sistema    ${USER_NOVO}    ${SENHA_NOVO}
    Wait Until Element Is Visible    ${TITULO_DASHBOARD}      timeout=5s
    Click Element                    ${LINK_MEU_PROGRESSO}
    Wait Until Location Is           ${URL_PROGRESSO}         timeout=5s
    Wait Until Element Is Visible    ${MENSAGEM_VAZIA}        timeout=5s

*** Keywords ***

Abrir Navegador Na Tela De Login
    Open Browser    ${URL_LOGIN}    ${NAVEGADOR}
    Maximize Browser Window

Fazer Login No Sistema
    [Arguments]     ${email_usuario}    ${senha_usuario}
    Input Text      ${CAMPO_EMAIL}      ${email_usuario}
    Input Text      ${CAMPO_SENHA}      ${senha_usuario}
    Click Button    ${BOTAO_LOGIN}
```

---

# 7. Relatório de Execução de Testes (Interface)

## Comando

```bash
robot contagem_treinos_inicial.robot
```

## Ambiente

| Item | Valor |
|--------|--------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Edge |
| Ambiente | Localhost |
| Data | 18/06/2026 |

## Evidências

| Caso | Resultado Esperado | Resultado Obtido | Status |
|--------|-------------------|------------------|---------|
| CT01 | Dashboard carregada com título "Painel Vida Ativa" | Validado |  Aprovado |
| CT02 | Tela de histórico exibindo mensagem de estado vazio | Validado |  Aprovado |

<img width="629" height="151" alt="Captura de tela 2026-06-18 011939" src="https://github.com/user-attachments/assets/3157c7f1-7829-4cf8-867c-06b81c1dc1f9" />

## Resumo Final

| Total de Testes | Aprovados | Reprovados |
|-----------------|------------|------------|
| 2 | 2 | 0 |

# Conclusão

A suíte de testes da **Contagem de Treinos Realizados – Estado Inicial (T21)** obteve **100% de aprovação**, validando com sucesso as regras **RN07** e **RF13** tanto na API quanto na interface do sistema. O backend retornou corretamente uma estrutura vazia para usuários sem histórico de treinos e respondeu adequadamente às requisições para usuários inexistentes, assegurando a consistência das informações armazenadas. Na camada de interface, a Dashboard e a tela **"Meu Progresso"** apresentaram corretamente o estado inicial da aplicação, exibindo a mensagem informativa de ausência de treinos realizados. Os resultados demonstram que a funcionalidade está estável, consistente e homologada para usuários recém-cadastrados sem histórico de atividades.

---
