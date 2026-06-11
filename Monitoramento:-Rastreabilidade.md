# Monitoramento: Matriz de Rastreabilidade

Esta página documenta a rastreabilidade dos testes do sistema "Vida Ativa", dividida conforme a contribuição individual de cada membro do grupo para a validação dos requisitos e segurança do software.

---

### 1. Requisitos do Sistema (R) e Modos de Falha (F)

**Requisitos (R):**
* **R1:** Cadastro de perfis (Idoso, Familiar, Profissional) e vinculação (RF01 a RF03).
* **R2:** Avaliação inicial obrigatória e classificação de perfil (RN01, RN02).
* **R3:** Cadastro de exercícios garantindo dados de segurança (RN-A01).
* **R4:** Criação de rotinas com duração entre 10 e 30 minutos (RN04, RN-A02).
* **R5:** Disponibilização de rotinas bloqueando contraindicações (RN03).
* **R6:** Registro da execução do treino pelo idoso ou familiar (RF10, RN05).
* **R7:** Coleta do feedback de dificuldade (Fácil, Moderado, Difícil) após o treino (RF11, RN06).
* **R8:** Painel de acompanhamento de histórico e progresso para idosos e familiares (RF12 a RF14).
* **R9:** Envio de lembretes e notificações de treino (RF15).
* **R10:** Requisitos de Qualidade (Tempo de resposta < 3s e usabilidade) (Plano de Qualidade).

**Modos de Falha Detalhados (F1.1 a F10.3):**
* **F1 (Cadastros):** F1.1 (CPF inválido) | F1.2 (Idoso inexistente) | F1.3 (E-mail duplicado)
* **F2 (Avaliação):** F2.1 (Acesso sem avaliação) | F2.2 (Fechar app no meio) | F2.3 (Sem aceite médico)
* **F3 (Exercícios):** F3.1 (Campo Nome em branco) | F3.2 (Descrição em branco) | F3.3 (Sem nível de dificuldade)
* **F4 (Rotinas):** F4.1 (Rotina < 10 min) | F4.2 (Rotina > 30 min) | F4.3 (Rotina vazia)
* **F5 (Contraindicações):** F5.1 (Limitação alterada/revogada) | F5.2 (Perfil sedentário com treino avançado) | F5.3 (Perfil inativado)
* **F6 (Rede e Banco):** F6.1 (Modo avião/offline) | F6.2 (Fechar app ao salvar) | F6.3 (Queda de banco)
* **F7 (Feedback):** F7.1 (Feedback vazio) | F7.2 (Texto livre inserido) | F7.3 (Injeção de número)
* **F8 (Painel/Histórico):** F8.1 (Acesso simultâneo) | F8.2 (Sem treinos/Empty state) | F8.3 (Erro no gráfico)
* **F9 (Notificações):** F9.1 (Sem permissão de push) | F9.2 (Spam de múltiplos disparos) | F9.3 (Erro ao puxar dados do usuário)
* **F10 (Performance/Usabilidade):** F10.1 (Carga > 500 conexões) | F10.2 (Zoom 150%/Tela reduzida) | F10.3 (Timeout com vídeo pesado)

---

### 2. Testes de Aceite (T1 a T30)

**Responsável: Brenda Leal**
* **T1:** Cadastrar Idoso com todos os dados obrigatórios com sucesso.
* **T2:** Cadastrar Familiar e vincular ao CPF de um Idoso existente.
* **T3:** Cadastrar Profissional de Saúde com CRM/CREF válido.
* **T4:** Responder avaliação inicial e receber classificação "Sedentário".
* **T5:** Responder avaliação inicial e receber classificação "Ativo Leve".

**Responsável: Douglas Simões**
* **T6:** Responder avaliação inicial e receber classificação "Ativo Moderado".
* **T7:** Cadastrar novo exercício preenchendo todos os dados corretamente.
* **T8:** Editar a descrição de um exercício já existente no banco de dados.
* **T9:** Cadastrar exercício marcando a opção "Sem contraindicações".
* **T10:** Criar e salvar uma rotina com exatos 10 minutos de duração.

**Responsável: Enã Araújo**
* **T11:** Criar e salvar uma rotina com exatos 20 minutos de duração.
* **T12:** Criar e salvar uma rotina com exatos 30 minutos de duração.
* **T13:** Acessar sistema como Sedentário e visualizar rotinas condizentes.
* **T14:** Ocultação correta de exercício de impacto para usuário com dor crônica.
* **T15:** Profissional disponibiliza rotina e o Idoso recebe no mesmo instante.

**Responsável: Eduardo Lopes**
* **T16:** Idoso conclui treino e o sistema registra data e status no banco.
* **T17:** Familiar registra conclusão de treino em nome do Idoso.
* **T18:** Histórico exibe ordenação correta das últimas atividades realizadas.
* **T19:** Selecionar feedback "Fácil" e registrar com sucesso.
* **T20:** Selecionar feedback "Moderado" e registrar com sucesso.

**Responsável: Eduardo Luciano**
* **T21:** Selecionar feedback "Difícil" e registrar com sucesso.
* **T22:** Painel do familiar atualiza dias ativos ao abrir a tela.
* **T23:** Painel do familiar atualiza tempo total de atividade na semana.
* **T24:** Administrador visualiza o número total de treinos realizados na plataforma.
* **T25:** Sistema envia notificação push às 08h00 para treino matinal agendado.

**Responsável: Henrique de Medeiros**
* **T26:** Sistema exibe lembrete interno ao abrir o aplicativo.
* **T27:** Familiar recebe notificação de que o idoso concluiu o treino do dia.
* **T28:** Tempo de carregamento da Home Page inferior a 3 segundos.
* **T29:** Tempo de carregamento da tela de rotinas inferior a 3 segundos.
* **T30:** Teste de usabilidade confirma 85% de sucesso no clique do botão "Concluir".

---

### 3. Testes de Controle de Falha (TF1 a TF30)

**Responsável: Brenda Leal**
* **TF1:** Tentar cadastrar Idoso informando CPF inválido.
* **TF2:** Tentar vincular Familiar a um Idoso inexistente.
* **TF3:** Tentar cadastrar dois Profissionais de saúde com o mesmo e-mail.
* **TF4:** Acessar tela de rotinas via link direto sem ter feito a avaliação.
* **TF5:** Fechar o aplicativo no meio da avaliação inicial (não salva estado).

**Responsável: Douglas Simões**
* **TF6:** Tentar enviar avaliação inicial sem aceitar o aviso médico.
* **TF7:** Salvar exercício deixando o campo "Nome" em branco.
* **TF8:** Salvar exercício deixando a "Descrição de execução" em branco.
* **TF9:** Salvar exercício sem definir "Nível de dificuldade".
* **TF10:** Tentar salvar rotina de treino com 9 minutos.

**Responsável: Enã Araújo**
* **TF11:** Tentar salvar rotina de treino com 31 minutos.
* **TF12:** Tentar salvar rotina de treino sem nenhum exercício.
* **TF13:** Alterar limitação médica do Idoso para testar revogação de rotina.
* **TF14:** Forçar exibição de rotina "Avançada" para usuário "Sedentário".
* **TF15:** Atribuir uma rotina a um perfil que foi inativado.

**Responsável: Eduardo Lopes**
* **TF16:** Tentar registrar treino com celular em Modo Avião (cache offline).
* **TF17:** Fechar o aplicativo imediatamente após clicar em "Salvar Treino".
* **TF18:** Simular queda do banco de dados na hora de salvar o treino.
* **TF19:** Tentar enviar feedback de dificuldade vazio.
* **TF20:** Tentar enviar texto livre no feedback.

**Responsável: Eduardo Luciano**
* **TF21:** Interceptor requisição e enviar número no feedback de dificuldade.
* **TF22:** Dois familiares acessando o painel do mesmo idoso simultaneamente.
* **TF23:** Acessar histórico de um idoso que nunca treinou (empty state).
* **TF24:** Interromper o carregamento do gráfico de progresso (erro no widget).
* **TF25:** Enviar lembrete com celular sem permissão de notificação.

**Responsável: Henrique de Medeiros**
* **TF26:** Disparar múltiplos lembretes seguidos simulando spam.
* **TF27:** Lembrete falha ao tentar puxar os dados do nome do usuário.
* **TF28:** Teste de carga com 500 conexões (Garantir resposta < 5s).
* **TF29:** Teste de tela reduzida (Zoom 150%) para idoso (botões escondidos).
* **TF30:** Inserir um vídeo de 1GB no cadastro de exercício (timeout).

---

### 4. Matriz de Rastreabilidade

| Teste | Responsável | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 | F1.1 | F1.2 | F1.3 | F2.1 | F2.2 | F2.3 | F3.1 | F3.2 | F3.3 | F4.1 | F4.2 | F4.3 | F5.1 | F5.2 | F5.3 | F6.1 | F6.2 | F6.3 | F7.1 | F7.2 | F7.3 | F8.1 | F8.2 | F8.3 | F9.1 | F9.2 | F9.3 | F10.1 | F10.2 | F10.3 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **T1** | Brenda Leal | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T2** | Brenda Leal | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T3** | Brenda Leal | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T4** | Brenda Leal | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T5** | Brenda Leal | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T6** | Douglas S. | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T7** | Douglas S. | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T8** | Douglas S. | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T9** | Douglas S. | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T10** | Douglas S. | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T11** | Enã Araújo | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T12** | Enã Araújo | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T13** | Enã Araújo | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T14** | Enã Araújo | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T15** | Enã Araújo | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T16** | Eduardo Lopes | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T17** | Eduardo Lopes | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T18** | Eduardo Lopes | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T19** | Eduardo Lopes | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T20** | Eduardo Lopes | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T21** | Eduardo Luciano | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T22** | Eduardo Luciano | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T23** | Eduardo Luciano | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T24** | Eduardo Luciano | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T25** | Eduardo Luciano | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T26** | Henrique M. | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T27** | Henrique M. | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T28** | Henrique M. | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T29** | Henrique M. | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **T30** | Henrique M. | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF1** | Brenda Leal | X | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF2** | Brenda Leal | X | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF3** | Brenda Leal | X | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF4** | Brenda Leal | - | X | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF5** | Brenda Leal | - | X | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF6** | Douglas S. | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF7** | Douglas S. | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF8** | Douglas S. | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF9** | Douglas S. | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF10** | Douglas S. | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF11** | Enã Araújo | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF12** | Enã Araújo | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF13** | Enã Araújo | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF14** | Enã Araújo | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF15** | Enã Araújo | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF16** | Eduardo Lopes | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF17** | Eduardo Lopes | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF18** | Eduardo Lopes | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - |
| **TF19** | Eduardo Lopes | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - |
| **TF20** | Eduardo Lopes | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - |
| **TF21** | Eduardo Luciano | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - |
| **TF22** | Eduardo Luciano | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - |
| **TF23** | Eduardo Luciano | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - |
| **TF24** | Eduardo Luciano | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - |
| **TF25** | Eduardo Luciano | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - |
| **TF26** | Henrique M. | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - | - |
| **TF27** | Henrique M. | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - | - |
| **TF28** | Henrique M. | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - | - |
| **TF29** | Henrique M. | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X | - |
| **TF30** | Henrique M. | - | - | - | - | - | - | - | - | - | X | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | - | X |