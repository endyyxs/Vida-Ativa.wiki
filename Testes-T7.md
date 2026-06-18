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
```text
==============================================================================
Api Avaliacao Inicial
==============================================================================
CT01 - T7: Deve
