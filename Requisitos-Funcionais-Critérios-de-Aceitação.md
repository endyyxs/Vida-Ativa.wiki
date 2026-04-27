
Este documento define as condições necessárias para que cada funcionalidade do sistema **Vida Ativa** seja considerada concluída e funcional.

---

### RF01 – Cadastro de Idosos
**Cenário:** Cadastro realizado com sucesso
* **Dado** que o usuário está na tela de cadastro inicial.
* **Quando** preencher todos os campos obrigatórios e informar suas limitações físicas.
* **Então** o sistema deve criar a conta e redirecionar para a Avaliação Inicial (RF04).

### RF02 – Cadastro de Familiares
**Cenário:** Vínculo de familiar com idoso
* **Dado** que o familiar concluiu seu cadastro.
* **Quando** inserir o código de convite ou CPF do idoso correspondente.
* **Então** o sistema deve estabelecer o vínculo e permitir a visualização do dashboard do idoso.

### RF03 – Cadastro de Profissionais
**Cenário:** Acesso ao painel administrativo
* **Dado** que um profissional de saúde foi cadastrado pela administração.
* **Quando** realizar o login com as credenciais autorizadas.
* **Então** o sistema deve liberar as funcionalidades de gestão de exercícios e rotinas.

### RF04 – Realização da Avaliação Inicial
**Cenário:** Bloqueio de uso sem avaliação
* **Dado** que um novo usuário idoso realizou o login.
* **Quando** tentar acessar a lista de treinos sem ter respondido o questionário.
* **Então** o sistema deve obrigatoriamente exibir o questionário de avaliação inicial.

### RF05 – Classificação do Perfil de Atividade
**Cenário:** Classificação automática pós-questionário
* **Dado** que o idoso finalizou a resposta do questionário.
* **Quando** o sistema processar as respostas.
* **Então** deve atribuir o perfil (Sedentário, Ativo Leve ou Moderado) e registrar no banco de dados.

### RF06 – Cadastro de Exercícios
**Cenário:** Upload de mídia pelo administrador
* **Dado** que o administrador está na tela de cadastro de exercícios.
* **Quando** preencher nome, descrição, contraindicações e anexar um vídeo/imagem.
* **Então** o sistema deve salvar o exercício e disponibilizá-lo para montagem de rotinas.

### RF07 – Gerenciamento de Rotinas de Treino
**Cenário:** Validação de duração da rotina
* **Dado** que o profissional está montando uma nova rotina.
* **Quando** o somatório do tempo dos exercícios for menor que 10 min ou maior que 30 min.
* **Então** o sistema deve exibir um alerta de impedimento conforme a RN04.

### RF08 – Disponibilização de Planos de Atividades
**Cenário:** Filtro por limitações físicas
* **Dado** que o usuário possui a limitação "Dificuldade de equilíbrio".
* **Quando** o sistema carregar a lista de treinos recomendados.
* **Então** não deve exibir exercícios marcados com a contraindicação de equilíbrio (RN03).

### RF09 – Visualização de Exercícios e Materiais
**Cenário:** Reprodução de vídeo instrutivo
* **Dado** que o idoso selecionou um exercício para realizar.
* **Quando** clicar no player de vídeo.
* **Então** o vídeo deve ser reproduzido sem erros e as instruções textuais devem estar visíveis.

### RF10 – Registro de Atividades Realizadas
**Cenário:** Salvamento de treino concluído
* **Dado** que o idoso chegou ao fim de uma rotina.
* **Quando** clicar no botão "Concluir Treino".
* **Então** o sistema deve gravar a data, a rotina e o status de conclusão no histórico.

### RF11 – Registro de Dificuldade do Treino
**Cenário:** Coleta de feedback subjetivo
* **Dado** que o treino foi marcado como concluído.
* **Quando** o sistema apresentar a pergunta "Qual foi a dificuldade?".
* **Então** o usuário deve conseguir selecionar entre Fácil, Moderado ou Difícil e salvar.

### RF12 – Histórico de Atividades
**Cenário:** Consulta de treinos passados
* **Dado** que o usuário ou familiar acessa a aba "Histórico".
* **Quando** houver registros de treinos anteriores.
* **Então** o sistema deve exibir uma lista organizada por data com os detalhes de cada atividade.

### RF13 – Acompanhamento de Progresso
**Cenário:** Atualização de indicadores
* **Dado** que o idoso concluiu um novo treino hoje.
* **Quando** visualizar o dashboard de progresso.
* **Então** o contador de "Dias Ativos" e "Tempo Total" deve ser atualizado instantaneamente.

### RF14 – Compartilhamento com Familiares
**Cenário:** Visualização remota de dados
* **Dado** que um familiar está vinculado a um idoso.
* **Quando** o familiar abrir o app no seu dispositivo.
* **Então** ele deve ver exatamente o mesmo progresso e histórico registrados pelo idoso.

### RF15 – Envio de Lembretes de Atividades
**Cenário:** Recebimento de notificação push
* **Dado** que o horário de treino agendado foi atingido.
* **Quando** o dispositivo estiver em modo standby.
* **Então** o sistema deve disparar uma notificação visual e sonora para o idoso.

### RF16 – Acompanhamento Geral pelo Administrador
**Cenário:** Geração de métricas globais
* **Dado** que o administrador acessa o painel de métricas.
* **Quando** solicitar o relatório de uso.
* **Então** o sistema deve exibir o total de usuários ativos e a média de treinos realizados por perfil.'