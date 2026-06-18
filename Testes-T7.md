Especificação e Relatório de Testes: Questionário Inicial de Avaliação (T7)
Responsável: Eduardo Lopes
Foco: RN01 e US01 – Avaliação inicial obrigatória antes de acessar as rotinas.

1. Modelagem de Teste de API - Particionamento de Equivalência (EP)
Endpoint: POST /api/usuarios/:id/avaliacao

Partições de Equivalência - Campos do Formulário
| ID Partição | Campo | Classe de Entrada Válida (Sucesso) | Classe de Entrada Inválida (Bloqueio / Erro) |
|---|---|---|---|
| P1 | Termo Médico (aceitouAvisoMedico) | Booleano `true` | Booleano `false` ou campo ausente |
| P2 | Perguntas do Quiz (respostas) | Array numérico preenchido. Ex: `[3, 4]` | Array vazio ou valores ausentes |

Casos de Teste API
CT01 - Partição P1: Termo Médico Não Aceito (Falha)
{
  "aceitouAvisoMedico": false,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
Resultado esperado: O sistema bloqueia a submissão e exige o aceite do termo de responsabilidade médica.

CT02 - Partição P1 e P2: Inserção de Dados Válidos (Sucesso)
{
  "aceitouAvisoMedico": true,
  "respostas": [3, 4],
  "limitacoesFisicas": []
}
Resultado esperado: Avaliação processada com sucesso, perfil clínico definido no banco Neon e acesso às rotinas liberado.

2. Documentação da API
Endpoint: Avaliação Inicial POST /api/usuarios/:id/avaliacao

Descrição: Submete as respostas do quiz de saúde de um usuário idoso, aceita o termo médico e define seu perfil clínico. O endpoint intercepta payloads que não possuam o aceite do termo de segurança.
Requisição Headers: Content-Type: application/json

Body:
{
  "aceitouAvisoMedico": "boolean",
  "respostas": "array",
  "limitacoesFisicas": "array"
}

Respostas
200 - Sucesso
{
  "mensagem": "Avaliação processada com sucesso!",
  "perfil": "ATIVO_LEVE",
  "usuario": { ... }
}

400 - Requisição Inválida (Termo não aceito)
{
  "error": "É obrigatório aceitar o aviso de responsabilidade médica para prosseguir."
}

3. Implementação dos Testes de API (Robot Framework)
Ambiente: Localhost (API)

Caso de Teste 01 - Falha (Termo não aceito)
*** Test Cases ***
CT01 - T7: Deve retornar erro 400 ao submeter avaliacao sem aceitar o termo medico
    ${respostas}=       Create List    ${3}    ${4}
    ${limitacoes}=      Create List
    ${body}=    Create Dictionary    aceitouAvisoMedico=${False}    respostas=${respostas}    limitacoesFisicas=${limitacoes}
    ${response}=    POST On Session    vidaativa    /usuarios/${USUARIO_ID}/avaliacao    json=${body}    expected_status=400
    Dictionary Should Contain Key    ${response.json()}    error

Caso de Teste 02 - Sucesso (Dados Válidos)
*** Test Cases ***
CT02 - T7: Deve processar a avaliacao com sucesso com todas as perguntas respondidas
    ${respostas}=       Create List    ${3}    ${4}
    ${limitacoes}=      Create List
    ${body}=    Create Dictionary    aceitouAvisoMedico=${True}    respostas=${respostas}    limitacoesFisicas=${limitacoes}
    ${response}=    POST On Session    vidaativa    /usuarios/${USUARIO_ID}/avaliacao    json=${body}    expected_status=200
    Dictionary Should Contain Key    ${response.json()}    perfil

4. Relatório de Execução de Testes de API (Evidências)
Ambiente: Local (localhost / Banco Neon)
Data de execução: 17/06/2026

Resultados por Caso de Teste
| CT01 (Termo não aceito): Expected 400 | Obtained 400 | Status: APROVADO |
| CT02 (Dados válidos): Expected 200 | Obtained 200 | Status: APROVADO |

Resumo Geral (API)
| Total de Testes | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

Saída da Execução (Robot Framework API)
==============================================================================
Api Avaliacao Inicial
==============================================================================
CT01 - T7: Deve retornar erro 400 ao submeter avaliacao sem aceitar... | PASS |
CT02 - T7: Deve processar a avaliacao com sucesso com todas as per... | PASS |
==============================================================================
Api Avaliacao Inicial                                                | PASS |
2 tests, 2 passed, 0 failed
==============================================================================

5. Teste de Interface (Robot)
A nível de interface, validamos se o bloqueio do backend reflete corretamente na exibição de erro na tela, e se o sucesso redireciona o usuário para o dashboard.

Tabela de Decisão
Interface: Tela de Avaliação Inicial (http://localhost:5173/quiz)

| Condição / Regra | CT01 (Bloqueio) | CT02 (Sucesso) |
|---|---|---|
| R1 - Termo médico marcado | N | S |
| R2 - Perguntas respondidas | S | S |
| Resultado Esperado | Mensagem de erro exibida e formulário retido | Avaliação concluída e redirecionamento para o dashboard |

2. Implementação dos testes (Robot Framework)
Suite de Teste: visual_avaliacao_inicial.robot

*** Test Cases ***
CT01 - T7 Visual: Deve bloquear submissao sem aceitar o termo medico
    Go To    ${URL_QUIZ}
    Select From List By Value    ${SELECT_P1}    3
    Select From List By Value    ${SELECT_P2}    4
    Click Button    ${BTN_SALVAR}
    Wait Until Element Is Visible    ${MSG_ERRO}    timeout=5s
    Element Should Contain           ${MSG_ERRO}    obrigatório aceitar

CT02 - T7 Visual: Deve processar avaliacao com sucesso com todas as perguntas respondidas
    Go To    ${URL_QUIZ}
    Select Checkbox    ${CHECK_TERMO}
    Select From List By Value    ${SELECT_P1}    3
    Select From List By Value    ${SELECT_P2}    4
    Click Button    ${BTN_SALVAR}
    Handle Alert    action=ACCEPT
    Wait Until Location Is    http://localhost:5173/dashboard    timeout=10s

3. Relatório de Execução de Testes (Interface)
Comando de execução utilizado: robot visual_avaliacao_inicial.robot

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:5173/quiz |
| Data de execução | 17/06/2026 |

Evidências dos Casos de Teste (Interface)
| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 - Termo em branco | Retenção do formulário e exibição de erro | Formulário retido e erro exibido | Aprovado |
| CT02 - Avaliação válida | Redirecionamento para o dashboard | Redirecionou com sucesso | Aprovado |

Resumo dos Resultados (Interface)
| Total de Testes | Aprovados | Reprovados |
|---|---|---|
| 2 | 2 | 0 |

Saída da Execução (Robot Framework Visual)
==============================================================================
Visual Avaliacao Inicial
==============================================================================
CT01 - T7 Visual: Deve bloquear submissao sem aceitar o termo medico... | PASS |
CT02 - T7 Visual: Deve processar avaliacao com sucesso com todas as... | PASS |
==============================================================================
Visual Avaliacao Inicial                                             | PASS |
2 tests, 2 passed, 0 failed
==============================================================================
