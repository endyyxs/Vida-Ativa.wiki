Esta página descreve os principais modos de falha identificados no sistema e as ações de controle baseadas em testes, com o objetivo de reduzir riscos e garantir o funcionamento adequado do sistema de acompanhamento de atividades físicas de idosos.

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>Análise e Controle de Risco de Produto (FMEA)</h2><p>A análise FMEA (Failure Mode and Effects Analysis) foi realizada para identificar possíveis modos de falha do sistema de gerenciamento de exercícios para idosos, avaliando seus impactos, causas potenciais e prioridades de tratamento por meio do cálculo do RPN (Risk Priority Number).</p>
ID | Função | Modo de Falha | Efeito da Falha | Causa Potencial | S | O | D | RPN
-- | -- | -- | -- | -- | -- | -- | -- | --
MF1 | Prescrição de Exercícios | Exercício incompatível com condição do idoso | Lesão ou agravamento da saúde | Falha na validação clínica | 10 | 3 | 3 | 90
MF2 | Reprodução de Mídia | Vídeo corrompido ou indisponível | Usuário não consegue executar exercício | Erro no upload ou armazenamento | 5 | 4 | 3 | 60
MF3 | Registro de Atividades | Exercício realizado não é salvo | Perda do histórico do paciente | Falha de persistência | 8 | 3 | 4 | 96
MF4 | Comunicação | Mensagem não enviada no chat | Falha na comunicação | Problema na API ou conexão | 6 | 4 | 3 | 72
MF5 | Controle de Acesso | Acesso indevido a área restrita | Exposição de dados sensíveis | Falha de autorização | 10 | 2 | 3 | 60
MF6 | Autenticação | Idoso não consegue acessar conta | Impossibilidade de utilizar o sistema | Erro no login | 7 | 4 | 3 | 84
MF7 | Notificações | Lembrete não enviado | Exercício pode ser esquecido | Falha no serviço de notificação | 5 | 5 | 4 | 100
MF8 | Exibição de Exercícios | Imagem incorreta vinculada | Execução incorreta do exercício | Erro de associação | 5 | 3 | 4 | 60
MF9 | Histórico Clínico | Histórico não carregado | Falta de informações para acompanhamento | Erro de consulta ao banco | 8 | 3 | 4 | 96
MF10 | Agendamento | Exercício agendado incorretamente | Atividade realizada em horário errado | Falha de calendário | 7 | 3 | 4 | 84
MF11 | Monitoramento | Tempo de execução incorreto | Avaliação errada do desempenho | Erro de cálculo | 6 | 3 | 4 | 72
MF12 | Cadastro de Exercícios | Exercício duplicado | Confusão para usuários | Falta de validação de unicidade | 4 | 4 | 3 | 48
MF13 | Exclusão de Dados | Exclusão sem confirmação | Perda acidental de informações | Falha de interface | 7 | 3 | 3 | 63
MF14 | Associação de Usuários | Profissional incorreto associado | Acompanhamento inadequado | Erro de vínculo | 8 | 2 | 4 | 64
MF15 | Upload de Imagens | Imagem não carregada | Exercício sem referência visual | Falha no upload | 4 | 4 | 3 | 48
MF16 | Formulários | Campo obrigatório ignorado | Dados incompletos | Falha de validação | 6 | 4 | 3 | 72
MF17 | Recuperação de Senha | Redefinição de senha incorreta | Usuário sem acesso | Erro no fluxo de recuperação | 7 | 3 | 4 | 84
MF18 | Sessão | Logout inesperado | Interrupção da utilização | Falha de gerenciamento de sessão | 5 | 4 | 4 | 80
MF19 | Exibição de Dados | Dados exibidos incorretamente | Decisões baseadas em informações erradas | Falha de integridade | 9 | 2 | 4 | 72
MF20 | Sincronização | Dados inconsistentes entre dispositivos | Informações divergentes | Falha de sincronização | 7 | 3 | 5 | 105
MF21 | Sequenciamento | Sequência incorreta de exercícios | Treino executado incorretamente | Erro de ordenação | 6 | 3 | 4 | 72
MF22 | Busca de Pacientes | Paciente não localizado | Dificuldade de acompanhamento | Falha de filtro | 5 | 3 | 4 | 60
MF23 | Busca de Exercícios | Pesquisa de exercícios falha | Exercícios não encontrados | Erro de indexação | 4 | 4 | 4 | 64
MF24 | Desempenho | Lentidão no sistema | Experiência prejudicada | Sobrecarga ou má otimização | 6 | 5 | 4 | 120
MF25 | Relatórios | Relatório incompleto | Análise incorreta do progresso | Falha na geração de dados | 7 | 3 | 4 | 84
MF26 | Histórico | Histórico apagado indevidamente | Perda de dados importantes | Falha de proteção | 9 | 2 | 5 | 90
MF27 | Backup | Backup não realizado | Perda permanente de dados | Falha na rotina automática | 10 | 2 | 5 | 100
MF28 | Notificações | Notificação enviada ao usuário errado | Vazamento de informações | Erro de destinatário | 9 | 2 | 4 | 72
MF29 | Chat | Histórico do chat não salvo | Perda da comunicação registrada | Falha de persistência | 6 | 3 | 4 | 72
MF30 | Cadastro de Pacientes | Cadastro inicial incorreto | Informações inconsistentes | Erro de validação | 8 | 3 | 4 | 96

<h3>Prioridades de Tratamento</h3><p>Os riscos com maior prioridade de tratamento, considerando o valor do RPN, são:</p><ol><li><p>MF24 – Lentidão no sistema (RPN = 120)</p></li><li><p>MF20 – Dados inconsistentes entre dispositivos (RPN = 105)</p></li><li><p>MF7 – Lembrete não enviado (RPN = 100)</p></li><li><p>MF27 – Backup não realizado (RPN = 100)</p></li><li><p>MF3 – Exercício realizado não é salvo (RPN = 96)</p></li><li><p>MF9 – Histórico não carregado (RPN = 96)</p></li><li><p>MF30 – Cadastro inicial incorreto (RPN = 96)</p></li></ol><p>Esses riscos devem receber prioridade na implementação de ações preventivas e corretivas para garantir a confiabilidade e a segurança do sistema.</p></body></html><!--EndFragment-->
</body>
</html>