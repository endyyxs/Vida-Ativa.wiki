Esta análise identifica riscos que impactam a segurança e saúde dos pacientes idosos, utilizando a metodologia FMEA (*Failure Mode and Effects Analysis*).

---

## 1. Critérios de Pontuação

Para garantir a objetividade do **RPN (Risk Priority Number)**, utilizamos as seguintes escalas:

| Nota | Severidade (Impacto) | Ocorrência (Frequência) | Detecção (Chance de Falha) |
|:---:|:---:|:---:|:---:|
| **1-3** | Baixo: Inconveniente menor | Remota: Raramente ocorre | Alta: Sistema detecta/impede |
| **4-6** | Médio: Afeta uso do sistema | Moderada: Ocorre ocasionalmente | Média: Detectado em testes |
| **7-8** | Alto: Interrompe tratamento | Alta: Ocorre frequentemente | Baixa: Só detectado em produção |
| **9-10** | Crítico: Risco à integridade | Muito Alta: Quase inevitável | Nula: O usuário é o primeiro a ver |

---

## 2. Quadro FMEA (Matriz de Criticidade)

Este quadro visual organiza os riscos da tabela detalhada com base na zona de criticidade (Severidade x Ocorrência).

| Severidade \ Ocorrência | 1-3 (Remota) | 4-6 (Moderada) | 7-10 (Alta) |
|:--- |:---:|:---:|:---:|
| **7-10 (Crítico)** | Médio Risco (F27) | **Alto Risco (F1, F3, F5, F19)** | **Alto Risco (F4)** |
| **4-6 (Médio)** | Baixo Risco | Médio Risco (F2, F8, F10, F20) | Médio Risco (F7, F24) |
| **1-3 (Baixo)** | Baixo Risco | Baixo Risco | Baixo Risco |

---

## 3. Tabela FMEA Detalhada (RPN)

| ID | Função | Modo de Falha | Severidade (S) | Ocorrência (O) | Detecção (D) | RPN (S*O*D) | Ação de Controle |
|:---|:---|:---|:---:|:---:|:---:|:---:|:---|
| **F1** | Cadastro | Exercício incompatível com idoso | 10 | 6 | 4 | **240** | TF1: Validação clínica automática |
| **F4** | Chat | Mensagem não enviada | 7 | 6 | 5 | **210** | TF4: Check de entrega e persistência |
| **F7** | Alerta | Lembrete não enviado | 6 | 7 | 5 | **210** | TF7: Teste automatizado de push |
| **F3** | Registro | Exercício realizado não é salvo | 8 | 5 | 5 | **200** | TF3: Mock de falha de banco e cache |
| **F10** | Agenda | Exercício agendado errado | 7 | 5 | 5 | **175** | TF10: Unit test de lógica de data |
| **F24** | Sistema | Lentidão extrema no carregamento | 6 | 7 | 4 | **168** | TF24: Stress test e análise de latência |

> *Nota: RPN > 150 é considerado nível de atenção alta, exigindo testes obrigatórios antes de cada release.*

---

## 4. Ações de Controle (Plano de Mitigação)

As ações abaixo foram priorizadas de acordo com o RPN calculado acima.

### [TF1] Validação Clínica (Controle de F1)
* **Procedimento:** Tentar cadastrar um exercício de "Salto" para um perfil "Sedentário com limitação de joelho".
* **Resultado esperado:** O sistema deve bloquear o cadastro e sugerir revisão.

### [TF3] Persistência em Modo Offline (Controle de F3)
* **Procedimento:** Simular queda de internet durante a conclusão do treino.
* **Resultado esperado:** Os dados devem ser salvos localmente e sincronizados ao retomar a conexão.

### [TF4] Garantia de Entrega (Controle de F4)
* **Procedimento:** Enviar mensagem de orientação do fisioterapeuta para o idoso.
* **Resultado esperado:** Status de "Enviado" e "Lido" devem ser atualizados no banco de dados.