# Especificação e Relatório de Testes: Duração da Rotina (T15 / T16)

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


-- | -- | -- | --
| CT01 (Borda Inválida - 9 min): Expected 400 | Obtained 400 | Status: APROVADO |

| CT02 (Borda Válida - 10 min): Expected 200 | Obtained 200 | Status: APROVADO |

| CT03 (Borda Válida - 30 min): Expected 200 | Obtained 200 | Status: APROVADO |

| CT04 (Borda Inválida - 31 min): Expected 400 | Obtained 400 | Status: APROVADO | 


Resumo Geral (API)

Total de Testes | Aprovados | Reprovados
-- | -- | --
4 | 4 | 0


## 5. Teste de Interface (Robot Framework)
Na interface do sistema, o input numérico (<input type="number">) utiliza propriedades nativas HTML5 como min="10" e max="30". O teste automatizado simula a inserção de valores inválidos pelas bordas externas para validar que o formulário impeça a submissão de dados inseguros.

Tabela de Decisão

Interface: Tela de Cadastro de Rotinas (http://localhost:5173/admin/rotina/nova)


Condição / Regra | CT01 (Sucesso) | CT02 (Sucesso) | CT03 (Bloqueio Mínimo) | CT04 (Bloqueio Máximo) 
-- | -- | -- | -- | --
R1 - Duração inserida >= 10 | S | S | N (Inserido 9) | S | 
R2 - Duração inserida <= 30 | S | S | S | N (Inserido 31) | 
Resultado Esperado | Cadastro realizado com sucesso | Cadastro realizado com sucesso | Formulário retido na tela (HTML5) | Formulário retido na tela (HTML5)

Implementação dos Testes de interface

Suite de Teste: cadastro_rotina.robot

```robot
*** Settings ***
Library         SeleniumLibrary
Library         String
# Abre o navegador e faz login uma única vez
Suite Setup     Logar no Sistema com Sucesso
# Fecha o navegador apenas quando os testes finalizarem
Suite Teardown  E fecha o navegador
# Antes de cada teste, apenas navega até a tela de cadastro através dos cliques
Test Setup      Acessar a pagina de cadastro de rotinas

*** Variables ***
${URL_LOGIN}        http://localhost:5173/
${URL_ROTINA}       http://localhost:5173/admin/rotina/nova
${BROWSER}          chrome

# Elementos da Tela de Login
${INPUT_EMAIL}      id=email
${INPUT_SENHA}      id=senha
${BTN_LOGIN}        id=btnlogin

# Elementos da Tela de Cadastro de Rotina
${INPUT_NOME}       id=nomeRotina
${INPUT_DURACAO}    id=duracao
${SELECT_PERFIL}    id=perfilClinico
${BTN_SALVAR}       id=btnSalvar
${LISTA_ROTINAS}    id=listaRotinas

${XPATH_CHECKBOX}   xpath=(//input[@type="checkbox" or @name="arrayExercicio"])[{INDEX}]

*** Test Cases ***
CT01 - Deve realizar o cadastro da rotina com tempo de duracao valido no limite maximo
    Dado que o administrador informa o nome da rotina           Alongamento Idoso Ativo
    E informa a duracao total da rotina                         30
    E seleciona o exercicio de numero                           1
    E seleciona o exercicio de numero                           2
    Quando solicitar o salvamento da rotina
    Entao o sistema deve redirecionar para a listagem de rotinas

CT02 - Deve realizar o cadastro da rotina com tempo de duracao valido no limite minimo
    Dado que o administrador informa o nome da rotina           Alongamento Idoso Ativo
    E informa a duracao total da rotina                         10
    E seleciona o exercicio de numero                           1
    E seleciona o exercicio de numero                           2
    Quando solicitar o salvamento da rotina
    Entao o sistema deve redirecionar para a listagem de rotinas    

CT03 - Deve reter o envio do formulario se a duracao for menor que o limite minimo
    Dado que o administrador informa o nome da rotina           Alongamento Rapido Demais
    E informa a duracao total da rotina                         9
    Quando solicitar o salvamento da rotina
    Entao a interface deve reter o envio da rotina impedindo o redirecionamento

CT04 - Deve reter o envio do formulario se a duracao ultrapassar o limite maximo
    Dado que o administrador informa o nome da rotina           Alongamento Exaustivo Invalido
    E informa a duracao total da rotina                         31
    Quando solicitar o salvamento da rotina
    Entao a interface deve reter o envio da rotina impedindo o redirecionamento

*** Keywords ***
Logar no Sistema com Sucesso
    Open Browser    ${URL_LOGIN}    ${BROWSER}    options=add_argument("--incognito")
    Maximize Browser Window
    Set Selenium Speed    0.3 seconds  
    
    # Preenche o Login
    Wait Until Element Is Visible    ${INPUT_EMAIL}    timeout=5s
    Input Text     ${INPUT_EMAIL}    dsimoess@teste.com
    Input Password    ${INPUT_SENHA}    123456789
    
    # Clica no Login
    Wait Until Element Is Visible    ${BTN_LOGIN}    timeout=10s
    Click Button    ${BTN_LOGIN}
    
    # Aguarda a Dashboard/Home carregar 
    Wait Until Element Is Visible    id=nomeApp    timeout=10s

Acessar a pagina de cadastro de rotinas
    ${PAST_URL}=    Get Location
    
    # Se o teste anterior terminou em sucesso, ele estará na tela de listagem.
    IF    '${PAST_URL}' != '${URL_ROTINA}'
        Wait Until Element Is Visible    id=rotina    timeout=5s
        Click Element                    id=rotina
        Wait Until Element Is Visible    id=btnRotina    timeout=5s
        Click Element                    id=btnRotina
    END
    
    # Aguarda o input principal da tela aparecer no DOM pelo React
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=10s

Dado que o administrador informa o nome da rotina
    [Arguments]    ${nome}
    Wait Until Element Is Visible    ${INPUT_NOME}    timeout=5s
    Clear Element Text               ${INPUT_NOME}
    Input Text                       ${INPUT_NOME}    ${nome}

E informa a duracao total da rotina
    [Arguments]    ${duracao}
    Wait Until Element Is Visible    ${INPUT_DURACAO}    timeout=5s
    Clear Element Text               ${INPUT_DURACAO}
    Input Text                       ${INPUT_DURACAO}    ${duracao}

E seleciona o exercicio de numero
    [Arguments]    ${posicao}
    ${REAL_LOCATOR}=    Replace String    ${XPATH_CHECKBOX}    {INDEX}    ${posicao}
    Wait Until Element Is Visible    ${REAL_LOCATOR}    timeout=5s
    # Garante o clique no elemento específico do array
    Click Element                    ${REAL_LOCATOR}

Quando solicitar o salvamento da rotina
    Wait Until Element Is Visible    ${BTN_SALVAR}    timeout=5s
    Click Button                     ${BTN_SALVAR}

Entao o sistema deve redirecionar para a listagem de rotinas
    Wait Until Element Is Visible    ${LISTA_ROTINAS}    timeout=10s

Entao a interface deve reter o envio da rotina impedindo o redirecionamento
    Location Should Be               ${URL_ROTINA}

E fecha o navegador
    Close Browser
```
Relatório de Execução de Testes de Interface

Comando de execução utilizado: robot cadastro_rotina.robot


Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:5173/admin/rotina/nova
Data de execução | 15/06/2026

Evidencias de testes

Caso de Teste | Resultado Esperado | Resultado Obtido | Status
-- | -- | -- | --
CT01 - Duração Válida (30 min) | Redirecionamento para a listagem | Redirecionou com sucesso | Aprovado 
CT02 - Duração válida (10 min) | Redirecionamento para a listagem | Redirecionou com sucesso  | Aprovado 
CT03 - Duração Inválida (9 min) | Retenção do formulário na tela | Formulário retido  | Aprovado 
CT04 - Duração Inválida (31 min) | Retenção do formulário na tela | Formulário retido  | Aprovado 

<img width="737" height="281" alt="image" src="https://github.com/user-attachments/assets/41bfc9e4-759a-49ae-bc18-80d1fcf2df65" />


Resumo geral Interface

Total de Testes | Aprovados | Reprovados
-- | -- | --
4 | 4 | 0


Conclusão: Os testes automatizados via Robot Framework ratificam que a regra de segurança clínica de tempo limítrofe (10 a 30 minutos) está corretamente resguardada nas duas extremidades de entrada na interface do usuário.