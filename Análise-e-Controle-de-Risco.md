# Análise e Controle de Risco de Produto

## Sistema de acompanhamento de idosos com fisioterapia e educação física

O sistema permite que profissionais de fisioterapia e educação física cadastrem exercícios para pacientes idosos por meio de vídeos e imagens ilustrativas, além do acompanhamento da execução das atividades, tempo de realização e comunicação via chat.

A análise FMEA foi aplicada com o objetivo de identificar possíveis modos de falha do produto, considerando riscos que possam impactar diretamente a segurança, a saúde e o acompanhamento dos pacientes idosos, desconsiderando aspectos de processo, gestão e operação.

---

# Tabela FMEA

| ID | Função do Sistema | Modo de Falha | Efeito da Falha | Causa Potencial | Severidade | Ocorrência | Detecção | RPN | Ação Recomendada |
|---|---|---|---|---|---:|---:|---:|---:|---|
| F1 | Cadastro de exercícios | Exercício incompatível com condição do idoso | Lesão ou agravamento clínico | Falta de validação clínica | 10 | 6 | 4 | 240 | Validar perfil clínico antes da liberação |
| F2 | Upload de vídeos | Vídeo corrompido ou indisponível | Execução incorreta do exercício | Falha no upload | 8 | 5 | 4 | 160 | Validar formato e reprodução automática |
| F3 | Registro de execução | Exercício realizado não é salvo | Perda de acompanhamento clínico | Falha no banco de dados | 8 | 5 | 5 | 200 | Teste de persistência e backup |
| F4 | Sistema de chat | Mensagem não enviada | Falta de orientação ao paciente | Falha de sincronização | 7 | 6 | 5 | 210 | Confirmar entrega e armazenamento |
| F5 | Controle de acesso | Paciente acessa área restrita | Alteração indevida de dados | Falha de autenticação | 9 | 4 | 3 | 108 | Reforçar permissões |
| F6 | Login | Idoso não consegue acessar conta | Interrupção do tratamento | Erro de autenticação | 7 | 5 | 4 | 140 | Melhorar validação de login |
| F7 | Notificações | Lembrete não enviado | Paciente esquece exercício | Falha no sistema de alerta | 6 | 7 | 5 | 210 | Teste automático de notificações |
| F8 | Imagens ilustrativas | Imagem errada vinculada | Execução incorreta | Erro manual de cadastro | 8 | 4 | 5 | 160 | Revisão automática do conteúdo |
| F9 | Histórico clínico | Histórico não carregado | Decisão inadequada do profissional | Erro na consulta ao banco | 9 | 4 | 4 | 144 | Teste de recuperação de dados |
| F10 | Agendamento | Exercício agendado incorretamente | Tratamento comprometido | Falha no calendário | 7 | 5 | 5 | 175 | Validação de agenda |
| F11 | Tempo de execução | Tempo salvo incorretamente | Avaliação errada do desempenho | Falha de cálculo | 7 | 5 | 4 | 140 | Validar cálculo de tempo |
| F12 | Cadastro | Exercício duplicado | Confusão para o paciente | Falha de validação | 5 | 6 | 5 | 150 | Impedir duplicidade |
| F13 | Exclusão | Exercício apagado sem confirmação | Perda de dados | Falta de confirmação | 7 | 4 | 5 | 140 | Adicionar confirmação |
| F14 | Vínculo profissional | Profissional errado associado | Acompanhamento incorreto | Erro no cadastro | 8 | 4 | 4 | 128 | Validar associação |
| F15 | Upload de imagem | Imagem não carregada | Falta de orientação visual | Falha no envio | 6 | 5 | 5 | 150 | Testar upload |
| F16 | Formulário | Campo obrigatório ignorado | Dados incompletos | Falha de validação | 6 | 6 | 4 | 144 | Validar preenchimento |
| F17 | Recuperação de senha | Senha redefinida incorretamente | Perda de acesso | Falha de autenticação | 7 | 4 | 5 | 140 | Validar redefinição |
| F18 | Sessão | Logout automático inesperado | Interrupção do uso | Erro de sessão | 5 | 6 | 5 | 150 | Revisar tempo de sessão |
| F19 | Dados do paciente | Dados exibidos incorretamente | Decisão clínica errada | Falha na consulta | 9 | 4 | 4 | 144 | Confirmar integridade |
| F20 | Sincronização | Dados diferentes mobile/web | Informação inconsistente | Falha de sincronização | 8 | 5 | 4 | 160 | Validar sincronização |
| F21 | Ordem dos exercícios | Exercícios fora da sequência | Execução inadequada | Erro de ordenação | 6 | 5 | 5 | 150 | Validar sequência |
| F22 | Filtro por paciente | Paciente não localizado | Atraso no atendimento | Falha na busca | 5 | 6 | 5 | 150 | Testar filtro |
| F23 | Busca de exercícios | Pesquisa não funciona | Dificuldade operacional | Erro de indexação | 5 | 5 | 5 | 125 | Corrigir busca |
| F24 | Performance | Lentidão no carregamento | Abandono do sistema | Excesso de dados | 6 | 7 | 4 | 168 | Otimizar carregamento |
| F25 | Relatórios | Relatório incompleto | Análise incorreta | Falha na geração | 7 | 5 | 4 | 140 | Validar relatório |
| F26 | Histórico | Histórico apagado | Perda de acompanhamento | Erro de exclusão | 8 | 4 | 5 | 160 | Criar proteção |
| F27 | Backup | Backup não realizado | Perda total de dados | Falha automática | 9 | 3 | 5 | 135 | Monitorar backup |
| F28 | Notificação | Notificação enviada ao paciente errado | Informação indevida | Erro de destinatário | 8 | 4 | 5 | 160 | Validar destinatário |
| F29 | Chat | Histórico do chat não salvo | Perda de comunicação | Falha no banco | 6 | 5 | 5 | 150 | Persistência do chat |
| F30 | Cadastro inicial | Paciente cadastrado incorretamente | Tratamento inadequado | Erro humano | 8 | 5 | 4 | 160 | Revisão do cadastro |

---

# Matriz FMEA

## Alto Risco

- F1 – Exercício incompatível com condição do idoso
- F3 – Registro de execução não salvo
- F4 – Falha no sistema de chat
- F7 – Notificação não enviada

## Médio Risco

- F2 – Vídeo corrompido
- F8 – Imagem errada vinculada
- F10 – Agendamento incorreto
- F24 – Lentidão no sistema

## Baixo Risco

- F5 – Falha no controle de acesso
- F6 – Falha no login
- F9 – Histórico não carregado

---

# Controle de Risco

## Ações de controle baseadas em teste

### TF1 – Validação clínica do exercício  
Modo de falha controlado: F1  
Verificar se o sistema impede o cadastro de exercícios incompatíveis com idade e condição clínica do paciente.

### TF2 – Integridade do vídeo  
Modo de falha controlado: F2  
Validar se o vídeo enviado pelo profissional pode ser reproduzido corretamente após o upload.

### TF3 – Persistência de execução  
Modo de falha controlado: F3  
Confirmar se o sistema salva corretamente a execução e o tempo do exercício realizado.

### TF4 – Entrega de mensagens  
Modo de falha controlado: F4  
Garantir que mensagens entre profissional e paciente sejam enviadas, recebidas e armazenadas.

### TF5 – Controle de permissões  
Modo de falha controlado: F5  
Verificar se apenas profissionais autenticados conseguem editar exercícios.

### TF6 – Autenticação de login  
Modo de falha controlado: F6  
Validar se o sistema permite login com credenciais válidas e bloqueia acessos inválidos.

### TF7 – Envio de notificações  
Modo de falha controlado: F7  
Confirmar se os lembretes automáticos são enviados corretamente ao paciente.

### TF8 – Correspondência da imagem  
Modo de falha controlado: F8  
Verificar se a imagem exibida corresponde corretamente ao exercício cadastrado.

### TF9 – Carregamento do histórico  
Modo de falha controlado: F9  
Garantir que o histórico clínico do paciente seja exibido corretamente.

### TF10 – Validação de agendamento  
Modo de falha controlado: F10  
Confirmar se os exercícios são agendados corretamente na data prevista.

### TF11 – Registro correto do tempo  
Modo de falha controlado: F11  
Validar se o tempo de execução do exercício é salvo corretamente.

### TF12 – Prevenção de duplicidade  
Modo de falha controlado: F12  
Verificar se o sistema impede o cadastro duplicado do mesmo exercício.

### TF13 – Confirmação de exclusão  
Modo de falha controlado: F13  
Garantir que a exclusão de exercícios só ocorra após confirmação do usuário.

### TF14 – Associação correta profissional-paciente  
Modo de falha controlado: F14  
Confirmar se o profissional correto está vinculado ao paciente certo.

### TF15 – Upload de imagem  
Modo de falha controlado: F15  
Validar se a imagem ilustrativa é enviada corretamente e permanece acessível.

### TF16 – Campos obrigatórios  
Modo de falha controlado: F16  
Verificar se o sistema impede o envio de formulários incompletos.

### TF17 – Redefinição de senha  
Modo de falha controlado: F17  
Confirmar se a redefinição de senha ocorre corretamente e com segurança.

### TF18 – Controle de sessão  
Modo de falha controlado: F18  
Validar se o logout automático ocorre apenas no tempo previsto.

### TF19 – Integridade dos dados  
Modo de falha controlado: F19  
Garantir que os dados exibidos do paciente sejam corretos e atualizados.

### TF20 – Sincronização entre dispositivos  
Modo de falha controlado: F20  
Confirmar se as informações permanecem iguais entre mobile e web.

### TF21 – Ordem correta dos exercícios  
Modo de falha controlado: F21  
Validar se os exercícios aparecem na sequência planejada pelo profissional.

### TF22 – Filtro por paciente  
Modo de falha controlado: F22  
Verificar se a busca por paciente retorna o usuário correto.

### TF23 – Busca de exercícios  
Modo de falha controlado: F23  
Confirmar se a pesquisa de exercícios funciona corretamente.

### TF24 – Desempenho do sistema  
Modo de falha controlado: F24  
Validar se vídeos e páginas carregam em tempo aceitável.

### TF25 – Geração de relatórios  
Modo de falha controlado: F25  
Garantir que os relatórios apresentem todas as informações necessárias.

### TF26 – Preservação do histórico  
Modo de falha controlado: F26  
Confirmar que o histórico não seja apagado sem autorização.

### TF27 – Execução do backup  
Modo de falha controlado: F27  
Validar se o backup automático ocorre corretamente e pode ser recuperado.

### TF28 – Destinatário correto  
Modo de falha controlado: F28  
Verificar se notificações são enviadas apenas ao paciente correto.

### TF29 – Persistência do chat  
Modo de falha controlado: F29  
Garantir que o histórico de mensagens permaneça salvo após novo acesso.

### TF30 – Validação do cadastro inicial  
Modo de falha controlado: F30  
Confirmar se os dados iniciais do paciente são cadastrados corretamente.