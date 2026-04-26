# Análise e Controle de Risco de Produto

## Sistema de acompanhamento de idosos com fisioterapia e educação física

O sistema permite que profissionais de fisioterapia e educação física cadastrem exercícios para pacientes idosos, utilizando vídeos e imagens ilustrativas, além do acompanhamento da execução das atividades, tempo de realização e comunicação por chat.

A análise FMEA foi aplicada para identificar possíveis modos de falha do produto, considerando riscos relacionados ao uso do sistema e impactos diretos na segurança e acompanhamento dos pacientes.

---

# Tabela FMEA

| ID | Função do Sistema | Modo de Falha | Efeito da Falha | Causa Potencial | Severidade | Ocorrência | Detecção | RPN |
|---|---|---|---|---|---:|---:|---:|---:|
| F1 | Cadastro de exercícios | Exercício incompatível com condição do idoso | Lesão ou agravamento clínico | Falta de validação clínica | 10 | 6 | 4 | 240 |
| F2 | Upload de vídeo | Vídeo corrompido | Execução incorreta | Falha no upload | 8 | 5 | 4 | 160 |
| F3 | Registro de execução | Exercício não salvo | Perda de acompanhamento | Falha no banco | 8 | 5 | 5 | 200 |
| F4 | Sistema de chat | Mensagem não enviada | Falta de orientação | Falha de sincronização | 7 | 6 | 5 | 210 |
| F5 | Controle de acesso | Paciente acessa área restrita | Alteração indevida | Falha de autenticação | 9 | 4 | 3 | 108 |
| F6 | Login | Idoso não consegue acessar conta | Interrupção do tratamento | Erro de login | 7 | 5 | 4 | 140 |
| F7 | Notificações | Lembrete não enviado | Paciente esquece exercício | Falha no alerta | 6 | 7 | 5 | 210 |
| F8 | Imagens | Imagem errada vinculada | Execução incorreta | Erro manual | 8 | 4 | 5 | 160 |
| F9 | Histórico clínico | Histórico não carregado | Decisão inadequada | Erro no banco | 9 | 4 | 4 | 144 |
| F10 | Agendamento | Exercício agendado errado | Tratamento comprometido | Falha no calendário | 7 | 5 | 5 | 175 |
| F11 | Tempo registrado | Tempo salvo incorretamente | Avaliação errada | Falha de cálculo | 7 | 5 | 4 | 140 |
| F12 | Cadastro | Exercício duplicado | Confusão para paciente | Erro de validação | 5 | 6 | 5 | 150 |
| F13 | Exclusão | Exercício apagado sem confirmação | Perda de dados | Falta de confirmação | 7 | 4 | 5 | 140 |
| F14 | Vínculo profissional | Profissional errado associado | Acompanhamento incorreto | Erro no cadastro | 8 | 4 | 4 | 128 |
| F15 | Upload de imagem | Imagem não carregada | Falta de orientação visual | Falha de envio | 6 | 5 | 5 | 150 |
| F16 | Formulário | Campo obrigatório ignorado | Dados incompletos | Falha de validação | 6 | 6 | 4 | 144 |
| F17 | Recuperação de senha | Senha redefinida incorretamente | Perda de acesso | Falha de autenticação | 7 | 4 | 5 | 140 |
| F18 | Sessão | Logout automático inesperado | Interrupção do uso | Erro de sessão | 5 | 6 | 5 | 150 |
| F19 | Dados do paciente | Dados exibidos incorretamente | Decisão clínica errada | Falha de consulta | 9 | 4 | 4 | 144 |
| F20 | Sincronização | Dados diferentes mobile/web | Informação inconsistente | Falha de sincronização | 8 | 5 | 4 | 160 |
| F21 | Ordem dos exercícios | Exercícios fora da sequência | Execução inadequada | Erro de ordenação | 6 | 5 | 5 | 150 |
| F22 | Filtro por paciente | Paciente não localizado | Atraso no atendimento | Falha de busca | 5 | 6 | 5 | 150 |
| F23 | Busca de exercícios | Pesquisa não funciona | Dificuldade operacional | Erro de indexação | 5 | 5 | 5 | 125 |
| F24 | Performance | Lentidão no carregamento | Usuário abandona uso | Excesso de dados | 6 | 7 | 4 | 168 |
| F25 | Relatórios | Relatório incompleto | Análise incorreta | Falha de geração | 7 | 5 | 4 | 140 |
| F26 | Histórico | Histórico apagado | Perda de acompanhamento | Erro de exclusão | 8 | 4 | 5 | 160 |
| F27 | Backup | Backup não realizado | Perda total de dados | Falha automática | 9 | 3 | 5 | 135 |
| F28 | Notificação | Enviada ao paciente errado | Informação indevida | Erro de destinatário | 8 | 4 | 5 | 160 |
| F29 | Chat | Histórico não salvo | Perda de comunicação | Falha no banco | 6 | 5 | 5 | 150 |
| F30 | Cadastro inicial | Paciente cadastrado errado | Tratamento inadequado | Erro humano | 8 | 5 | 4 | 160 |

---

# Controle de Risco

## Testes de Controle de Falha

### TF1 – Validar compatibilidade clínica do exercício  
Controla F1

### TF2 – Testar reprodução correta de vídeo  
Controla F2

### TF3 – Testar persistência do registro de execução  
Controla F3

### TF4 – Validar envio e recebimento de mensagens  
Controla F4

### TF5 – Testar permissões de acesso  
Controla F5

### TF6 – Testar autenticação de login  
Controla F6

### TF7 – Validar envio de notificações automáticas  
Controla F7

### TF8 – Confirmar correspondência da imagem ilustrativa  
Controla F8

### TF9 – Testar carregamento do histórico clínico  
Controla F9

### TF10 – Validar agendamento correto  
Controla F10

### TF11 – Verificar registro correto do tempo  
Controla F11

### TF12 – Impedir cadastro duplicado  
Controla F12

### TF13 – Confirmar exclusão com validação  
Controla F13

### TF14 – Validar vínculo correto profissional-paciente  
Controla F14

### TF15 – Testar upload correto de imagem  
Controla F15

### TF16 – Validar campos obrigatórios  
Controla F16

### TF17 – Testar redefinição de senha  
Controla F17

### TF18 – Validar tempo de sessão  
Controla F18

### TF19 – Confirmar exibição correta dos dados  
Controla F19

### TF20 – Testar sincronização entre dispositivos  
Controla F20

### TF21 – Validar ordem correta dos exercícios  
Controla F21

### TF22 – Testar filtro de busca por paciente  
Controla F22

### TF23 – Validar busca de exercícios  
Controla F23

### TF24 – Testar desempenho de carregamento  
Controla F24

### TF25 – Confirmar geração completa de relatórios  
Controla F25

### TF26 – Validar preservação do histórico  
Controla F26

### TF27 – Testar execução automática de backup  
Controla F27

### TF28 – Confirmar envio correto de notificações  
Controla F28

### TF29 – Validar persistência do histórico do chat  
Controla F29

### TF30 – Testar validação do cadastro inicial  
Controla F30