Esta página descreve os principais modos de falha identificados no sistema e as ações de controle baseadas em testes, com o objetivo de reduzir riscos e garantir o funcionamento adequado do sistema de acompanhamento de atividades físicas de idosos.

----

## MF1: Exercício incompatível com condição do idoso

**Descrição:** O sistema permite o cadastro de exercícios inadequados para a condição clínica do idoso.

**Ação:** Teste de validação clínica.

**Teste:** Verificar se o sistema bloqueia exercícios incompatíveis com idade e condição do paciente.

## MF2: Vídeo corrompido ou indisponível

**Descrição:** O sistema não exibe corretamente vídeos de exercícios.

**Ação:** Teste de upload e reprodução de mídia.

**Teste:** Enviar vídeos e verificar se são reproduzidos corretamente.

## MF3: Exercício realizado não é salvo

**Descrição:** Atividades realizadas não são registradas no sistema.

**Ação:** Teste de persistência.

**Teste:** Registrar atividade e verificar armazenamento no banco.

## MF4: Mensagem não enviada no chat

**Descrição:** Mensagens entre profissional e paciente não são entregues.

**Ação:** Teste de comunicação.

**Teste:** Enviar mensagens e verificar envio e recebimento.

## MF5: Acesso indevido a área restrita

**Descrição:** Usuário acessa funcionalidades sem permissão.

**Ação:** Teste de autorização.

**Teste:** Tentar acessar áreas restritas sem permissão.

## MF6: Idoso não consegue acessar conta

Descrição: Falha no login impede acesso ao sistema.

**Ação:** Teste de autenticação.

**Teste:** Validar login com dados corretos e incorretos.

## MF7: Lembrete não enviado

**Descrição:** Notificações de exercícios não chegam ao usuário.

**Ação:** Teste de notificações.

**Teste:** Configurar lembretes e verificar envio.

## MF8: Imagem incorreta vinculada

**Descrição:** Imagem exibida não corresponde ao exercício.

**Ação:** Teste de validação de conteúdo.

**Teste:** Comparar imagem com exercício cadastrado.

## MF9: Histórico não carregado

**Descrição:** Histórico clínico não é exibido.

**Ação:** Teste de recuperação de dados.

**Teste:** Acessar histórico e verificar exibição.

## MF10: Exercício agendado incorretamente

**Descrição:** Exercícios são agendados em datas erradas.

**Ação:** Teste de agendamento.

**Teste:** Criar agendamento e validar datas.

## MF11: Tempo de execução incorreto

**Descrição:** Tempo do exercício é registrado de forma errada.

**Ação:** Teste de cálculo.

**Teste:** Executar atividade e validar tempo salvo.

## MF12: Exercício duplicado

**Descrição:** Sistema permite cadastro duplicado.

**Ação:** Teste de unicidade.

**Teste:** Cadastrar exercício repetido.

## MF13: Exclusão sem confirmação

**Descrição:** Dados são apagados sem aviso.

**Ação:** Teste de confirmação.

**Teste:** Excluir item e verificar confirmação.

## MF14: Profissional incorreto associado

**Descrição:** Vínculo errado entre profissional e paciente.

**Ação:** Teste de associação.

**Teste:** Verificar vínculo após cadastro.

## MF15: Imagem não carregada

**Descrição:** Falha no upload de imagem.

**Ação:** Teste de upload.

**Teste:** Enviar imagem e validar exibição.

## MF16: Campo obrigatório ignorado

**Descrição:** Sistema aceita formulário incompleto.

**Ação:** Teste de validação.

**Teste:** Enviar formulário incompleto.

## MF17: Redefinição de senha incorreta

**Descrição:** Usuário não consegue redefinir senha corretamente.

**Ação:** Teste de recuperação de senha.

**Teste:** Executar fluxo de redefinição.

## MF18: Logout inesperado

**Descrição:** Sistema encerra sessão indevidamente.

**Ação:** Teste de sessão.

**Teste:** Permanecer logado e verificar comportamento.

## MF19: Dados exibidos incorretamente

**Descrição:** Informações do paciente estão erradas.

**Ação:** Teste de integridade.

**Teste:** Comparar dados exibidos com banco.

## MF20: Dados inconsistentes entre dispositivos

**Descrição:** Informações diferem entre web e mobile.

**Ação:** Teste de sincronização.

**Teste:** Acessar com dispositivos diferentes.

## MF21: Sequência incorreta de exercícios

**Descrição:** Exercícios aparecem fora de ordem.

**Ação:** Teste de ordenação.

**Teste:** Verificar sequência exibida.

## MF22: Paciente não localizado

**Descrição:** Sistema não encontra paciente na busca.

**Ação:** Teste de filtro.

**Teste:** Buscar paciente cadastrado.

## MF23: Pesquisa de exercícios falha

**Descrição:** Busca não retorna resultados.

**Ação:** Teste de busca.

**Teste:** Pesquisar exercícios existentes.

## MF24: Lentidão no sistema

**Descrição:** Sistema demora para responder.

**Ação:** Teste de desempenho.

**Teste:** Medir tempo de carregamento.

## MF25: Relatório incompleto

**Descrição:** Relatórios não apresentam todos os dados.

**Ação:** Teste de geração.

**Teste:** Gerar relatório e validar conteúdo.

## MF26: Histórico apagado indevidamente

**Descrição:** Dados históricos são perdidos.

**Ação:** Teste de proteção de dados.

**Teste:** Verificar exclusão e recuperação.

## MF27: Backup não realizado

**Descrição:** Sistema não realiza backup automático.

**Ação:** Teste de backup.

**Teste:** Verificar execução e restauração.

## MF28: Notificação enviada ao usuário errado

**Descrição:** Informações são enviadas ao destinatário incorreto.

**Ação:** Teste de validação de destinatário.

**Teste:** Enviar notificação e verificar receptor.

## MF29: Histórico do chat não salvo

**Descrição:** Conversas não são armazenadas.

**Ação:** Teste de persistência.

**Teste:** Enviar mensagens e reabrir sistema.

## MF30: Cadastro inicial incorreto

**Descrição:** Dados do paciente são cadastrados de forma errada.

**Ação:** Teste de validação de cadastro.

**Teste:** Inserir dados e validar consistência.