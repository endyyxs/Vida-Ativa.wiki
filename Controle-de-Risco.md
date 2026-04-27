Esta página descreve os principais modos de falha identificados no sistema e as ações de controle baseadas em testes, com o objetivo de reduzir riscos e garantir o funcionamento adequado do sistema de acompanhamento de atividades físicas de idosos.

----

## Integrante 1
###  F1: Cadastro com dados inválidos
Descrição do modo de falha: O sistema permite cadastro com dados incompletos ou inválidos.
Ação de controle (teste): Teste de validação de formulário.
Descrição sucinta do teste: Inserir campos vazios e dados inválidos para verificar bloqueio.
### F2: Idade do idoso não validada
Descrição: Sistema aceita idades incoerentes (ex: negativas).
Ação de controle: Teste de validação de regras.
Teste: Inserir idades inválidas e verificar rejeição.
### F3: Duplicação de cadastro
Descrição: Mesmo usuário pode ser cadastrado mais de uma vez.
Ação: Teste de unicidade.
Teste: Tentar cadastrar com mesmo CPF/email.
### F4: Falha no login
Descrição: Usuário válido não consegue acessar.
Ação: Teste de autenticação.
Teste: Login com credenciais corretas e incorretas.
### F5: Sessão expira incorretamente
Descrição: Sistema desloga usuário inesperadamente.
Ação: Teste de sessão.
Teste: Permanecer logado por tempo prolongado.
## Integrante 2
### F6: Exercícios não são exibidos
Descrição: Planos não aparecem para usuários.
Ação: Teste de integração.
Teste: Cadastrar plano e verificar exibição.
### F7: Vídeos não carregam
Descrição: Conteúdo multimídia não é exibido.
Ação: Teste de mídia.
Teste: Acessar vídeos em diferentes dispositivos.
### F8: Conteúdo errado exibido
Descrição: Exercícios incorretos são mostrados.
Ação: Teste funcional.
Teste: Validar correspondência entre plano e usuário.
### F9: Falha ao atualizar plano
Descrição: Alterações não são salvas.
Ação: Teste de persistência.
Teste: Editar plano e recarregar página.
### F10: Exclusão incorreta de planos
Descrição: Plano errado é removido.
Ação: Teste de exclusão.
Teste: Excluir e verificar impacto.
## Integrante 3
### F11: Registro de atividade não salvo
Descrição: Atividade realizada não é registrada.
Ação: Teste de banco de dados.
Teste: Registrar e verificar armazenamento.
### F12: Registro duplicado
Descrição: Sistema registra atividade mais de uma vez.
Ação: Teste de repetição.
Teste: Enviar múltiplos cliques.
### F13: Dados inconsistentes
Descrição: Informações exibidas não batem com banco.
Ação: Teste de consistência.
Teste: Comparar dados front/back-end.
### F14: Histórico não atualizado
Descrição: Novos dados não aparecem.
Ação: Teste de atualização.
Teste: Atualizar e verificar tela.
### F15: Perda de dados
Descrição: Dados desaparecem após uso.
Ação: Teste de persistência.
Teste: Reiniciar sistema e validar dados.
## Integrante 4
### F16: Acesso não autorizado
Descrição: Usuário acessa dados restritos.
Ação: Teste de autorização.
Teste: Acessar áreas sem permissão.
### F17: Falha na criptografia
Descrição: Dados trafegam sem segurança.
Ação: Teste de segurança.
Teste: Verificar uso de HTTPS.
### F18: Senhas fracas aceitas
Descrição: Sistema aceita senha insegura.
Ação: Teste de validação.
Teste: Criar senha simples.
### F19: Exposição de dados sensíveis
Descrição: Dados aparecem sem proteção.
Ação: Teste de segurança.
Teste: Verificar logs e respostas.
### F20: Sessão não expira
Descrição: Usuário permanece logado indefinidamente.
Ação: Teste de sessão.
Teste: Inatividade prolongada.
## Integrante 5
### F21: Lentidão no carregamento
Descrição: Sistema demora para responder.
Ação: Teste de desempenho.
Teste: Medir tempo de resposta.
### F22: Travamento do sistema
Descrição: Sistema congela durante uso.
Ação: Teste de carga.
Teste: Simular múltiplos acessos.
### F23: Erro em dispositivos móveis
Descrição: Sistema não funciona corretamente no celular.
Ação: Teste responsivo.
Teste: Acessar em diferentes telas.
### F24: Incompatibilidade de navegador
Descrição: Sistema falha em navegadores diferentes.
Ação: Teste cross-browser.
Teste: Testar Chrome, Edge, etc.
### F25: Interface confusa
Descrição: Usuário não entende como usar.
Ação: Teste de usabilidade.
Teste: Observar usuários executando tarefas.
## Integrante 6
### F26: Notificações não enviadas
Descrição: Usuário não recebe lembretes.
Ação: Teste de notificação.
Teste: Configurar e verificar envio.
### F27: Notificações duplicadas
Descrição: Usuário recebe mensagens repetidas.
Ação: Teste de repetição.
Teste: Monitorar envios.
### F28: Falha na comunicação familiar
Descrição: Dados não são compartilhados corretamente.
Ação: Teste de sincronização.
Teste: Acessar com múltiplos usuários.
### F29: Erro ao cadastrar profissional
Descrição: Profissional não consegue se registrar.
Ação: Teste funcional.
Teste: Simular cadastro completo.
### F30: Sistema indisponível
Descrição: Sistema fica fora do ar.
Ação: Teste de disponibilidade.
Teste: Monitorar uptime.