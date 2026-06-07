Esta página descreve os principais modos de falha identificados no sistema e as ações de controle baseadas em testes, com o objetivo de reduzir riscos e garantir o funcionamento adequado do sistema de acompanhamento de atividades físicas de idosos.

| ID | Modo de Falha | S | O | D | RPN |
|----|---------------|---|---|---|-----|
| MF1 | Exercício incompatível com condição do idoso | 10 | 3 | 3 | 90 |
|----|---------------|---|---|---|-----|
| MF2 | Vídeo corrompido ou indisponível | 5 | 4 | 3 | 60 |
|----|---------------|---|---|---|-----|
| MF3 | Exercício realizado não é salvo | 8 | 3 | 4 | 96 |
|----|---------------|---|---|---|-----|
| MF4 | Mensagem não enviada no chat | 6 | 4 | 3 | 72 |
|----|---------------|---|---|---|-----|
| MF5 | Acesso indevido a área restrita | 10 | 2 | 3 | 60 |
|----|---------------|---|---|---|-----|
| MF6 | Idoso não consegue acessar conta | 7 | 4 | 3 | 84 |
|----|---------------|---|---|---|-----|
| MF7 | Lembrete não enviado | 5 | 5 | 4 | 100 |
|----|---------------|---|---|---|-----|
| MF8 | Imagem incorreta vinculada | 5 | 3 | 4 | 60 |
|----|---------------|---|---|---|-----|
| MF9 | Histórico não carregado | 8 | 3 | 4 | 96 |
|----|---------------|---|---|---|-----|
| MF10 | Exercício agendado incorretamente | 7 | 3 | 4 | 84 |
|----|---------------|---|---|---|-----|
| MF11 | Tempo de execução incorreto | 6 | 3 | 4 | 72 |
|----|---------------|---|---|---|-----|
| MF12 | Exercício duplicado | 4 | 4 | 3 | 48 |
|----|---------------|---|---|---|-----|
| MF13 | Exclusão sem confirmação | 7 | 3 | 3 | 63 |
|----|---------------|---|---|---|-----|
| MF14 | Profissional incorreto associado | 8 | 2 | 4 | 64 |
|----|---------------|---|---|---|-----|
| MF15 | Imagem não carregada | 4 | 4 | 3 | 48 |
|----|---------------|---|---|---|-----|
| MF16 | Campo obrigatório ignorado | 6 | 4 | 3 | 72 |
|----|---------------|---|---|---|-----|
| MF17 | Redefinição de senha incorreta | 7 | 3 | 4 | 84 |
|----|---------------|---|---|---|-----|
| MF18 | Logout inesperado | 5 | 4 | 4 | 80 |
|----|---------------|---|---|---|-----|
| MF19 | Dados exibidos incorretamente | 9 | 2 | 4 | 72 |
|----|---------------|---|---|---|-----|
| MF20 | Dados inconsistentes entre dispositivos | 7 | 3 | 5 | 105 |
|----|---------------|---|---|---|-----|
| MF21 | Sequência incorreta de exercícios | 6 | 3 | 4 | 72 |
|----|---------------|---|---|---|-----|
| MF22 | Paciente não localizado | 5 | 3 | 4 | 60 |
|----|---------------|---|---|---|-----|
| MF23 | Pesquisa de exercícios falha | 4 | 4 | 4 | 64 |
|----|---------------|---|---|---|-----|
| MF24 | Lentidão no sistema | 6 | 5 | 4 | 120 |
|----|---------------|---|---|---|-----|
| MF25 | Relatório incompleto | 7 | 3 | 4 | 84 |
|----|---------------|---|---|---|-----|
| MF26 | Histórico apagado indevidamente | 9 | 2 | 5 | 90 |
|----|---------------|---|---|---|-----|
| MF27 | Backup não realizado | 10 | 2 | 5 | 100 |
|----|---------------|---|---|---|-----|
| MF28 | Notificação enviada ao usuário errado | 9 | 2 | 4 | 72 |
|----|---------------|---|---|---|-----|
| MF29 | Histórico do chat não salvo | 6 | 3 | 4 | 72 |
|----|---------------|---|---|---|-----|
| MF30 | Cadastro inicial incorreto | 8 | 3 | 4 | 96 |



## Plano de Testes dos Modos de Falha

### MF1 – Exercício incompatível com condição do idoso

**Teste:** Verificar se o sistema bloqueia exercícios incompatíveis com idade e condição do paciente.

### MF2 – Vídeo corrompido ou indisponível

**Teste:** Enviar vídeos e verificar se são reproduzidos corretamente.

### MF3 – Exercício realizado não é salvo

**Teste:** Registrar atividade e verificar armazenamento no banco de dados.

### MF4 – Mensagem não enviada no chat

**Teste:** Enviar mensagens e verificar envio e recebimento.

### MF5 – Acesso indevido a área restrita

**Teste:** Tentar acessar áreas restritas sem permissão.

### MF6 – Idoso não consegue acessar conta

**Teste:** Validar login com dados corretos e incorretos.

### MF7 – Lembrete não enviado

**Teste:** Configurar lembretes e verificar envio das notificações.

### MF8 – Imagem incorreta vinculada

**Teste:** Comparar a imagem exibida com o exercício cadastrado.

### MF9 – Histórico não carregado

**Teste:** Acessar o histórico do paciente e verificar a exibição das informações.

### MF10 – Exercício agendado incorretamente

**Teste:** Criar um agendamento e validar as datas registradas.

### MF11 – Tempo de execução incorreto

**Teste:** Executar uma atividade e validar o tempo salvo no sistema.

### MF12 – Exercício duplicado

**Teste:** Tentar cadastrar um exercício já existente.

### MF13 – Exclusão sem confirmação

**Teste:** Excluir um item e verificar a exibição da confirmação.

### MF14 – Profissional incorreto associado

**Teste:** Verificar o vínculo entre profissional e paciente após o cadastro.

### MF15 – Imagem não carregada

**Teste:** Realizar upload de imagem e validar sua exibição.

### MF16 – Campo obrigatório ignorado

**Teste:** Enviar formulário incompleto e verificar a validação.

### MF17 – Redefinição de senha incorreta

**Teste:** Executar o fluxo completo de recuperação de senha.

### MF18 – Logout inesperado

**Teste:** Permanecer logado por período prolongado e verificar a estabilidade da sessão.

### MF19 – Dados exibidos incorretamente

**Teste:** Comparar os dados exibidos com os armazenados no banco de dados.

### MF20 – Dados inconsistentes entre dispositivos

**Teste:** Acessar a mesma conta em dispositivos diferentes e comparar as informações apresentadas.

### MF21 – Sequência incorreta de exercícios

**Teste:** Verificar a ordem de exibição dos exercícios em um plano de treino.

### MF22 – Paciente não localizado

**Teste:** Buscar um paciente previamente cadastrado utilizando diferentes filtros.

### MF23 – Pesquisa de exercícios falha

**Teste:** Pesquisar exercícios existentes e validar os resultados retornados.

### MF24 – Lentidão no sistema

**Teste:** Medir o tempo de carregamento das principais funcionalidades.

### MF25 – Relatório incompleto

**Teste:** Gerar relatório e validar a presença de todas as informações esperadas.

### MF26 – Histórico apagado indevidamente

**Teste:** Verificar o comportamento após exclusão e a possibilidade de recuperação dos dados.

### MF27 – Backup não realizado

**Teste:** Validar a execução da rotina de backup e a restauração dos dados.

### MF28 – Notificação enviada ao usuário errado

**Teste:** Enviar notificações e confirmar o destinatário correto.

### MF29 – Histórico do chat não salvo

**Teste:** Enviar mensagens, encerrar a sessão e verificar a persistência das conversas.

### MF30 – Cadastro inicial incorreto

**Teste:** Inserir dados de cadastro e validar a consistência das informações armazenadas.
