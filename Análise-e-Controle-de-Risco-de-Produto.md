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