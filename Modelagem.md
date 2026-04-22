# T1 — Partição de Equivalência
**(Foco na RN06 – Feedback do usuário)**
Cenário: O idoso terminou o treino e o sistema pede para ele avaliar a dificuldade.

* Entrada válida: Selecionar "Fácil", "Moderado" ou "Difícil".

* Entrada inválida: Enviar o formulário vazio, digitar texto livre (ex: "Cansei muito") ou enviar valores numéricos (ex: 10).

* Resultado esperado: O sistema só conclui o registro do treino (RN05) se a opção selecionada pertencer estritamente à partição válida. Caso contrário, o botão de enviar fica desabilitado ou exibe um alerta.

# **T2 — Valor de Borda**
**(Foco na RN04 – Limitação de duração do treino e RN-A02)**
Cenário: O profissional/administrador está no painel criando uma nova rotina de treinos para os idosos.

* **Regra:** A duração da rotina deve ter entre 10 e 30 minutos.

* **Testes de Limite Inferior:**

* 9 minutos → **Inválido **(Sistema bloqueia e exibe erro: "A rotina deve ter no mínimo 10 minutos").

* 10 minutos → **Válido** (Sistema permite salvar).

* **Testes de Limite Superior:**

* 30 minutos → **Válido **(Sistema permite salvar).

* 31 minutos → **Inválido **(Sistema bloqueia e exibe erro: "A rotina não pode ultrapassar 30 minutos por segurança").

# **T3 — Tabela de Decisão 1: Acesso aos Treinos**
| Questionário Inicial (RN01) | Aceitou Aviso Médico (Premissa) | Resultado Esperado do Sistema |
| :--- | :--- | :--- |
| **Realizado** | **Sim** | **Acesso Liberado:** Mostra a tela de rotinas recomendadas (RN02). |
| **Realizado** | **Não** | **Acesso Bloqueado:** Exibe o termo médico para aceite. |
| **Pendente** | **Sim** | **Acesso Bloqueado:** Redireciona para o Questionário de Avaliação. |
| **Pendente** | **Não** | **Acesso Bloqueado:** Redireciona primeiro para o Aviso, depois Questionário. |

# **T4 — Tabela de Decisão 2: Sugestão de Rotinas Seguras**
| Perfil do Idoso (RN02) | Rotina tem Contraindicação para o Idoso? (RN03) | Resultado Esperado do Sistema |
| :--- | :--- | :--- |
| **Sedentário** | **Não** | **Exibir Rotina:** Rotina de nível sedentário é sugerida. |
| **Sedentário** | **Sim** | **Ocultar Rotina:** Mesmo sendo para sedentários, é bloqueada por segurança. |
| **Ativo Leve** | **Não** | **Exibir Rotina:** Rotina de nível ativo leve é sugerida. |
| **Qualquer Perfil** | **Sim** | **Ocultar Rotina:** A regra de restrição (RN03) anula a classificação de perfil. |

# **T5 — Partição de Equivalência (Administração)**
**(Foco na RN-A01 e Restrições de Cadastro de Exercício)**
Cenário: Administrador cadastrando um novo exercício no banco de dados.

* Entrada válida: Preencher Nome do exercício + Descrição da execução + Nível de dificuldade (com ou sem contraindicações preenchidas, já que são aplicáveis apenas quando necessário).

* Entrada inválida: Deixar Nome, Descrição ou Nível de dificuldade em branco.

* Resultado esperado: O sistema bloqueia o cadastro e exige o preenchimento de todos os dados cruciais para garantir a execução segura exigida pela regra.