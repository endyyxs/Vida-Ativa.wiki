Esta página descreve os principais modos de falha identificados no sistema e as ações de controle baseadas em testes, com o objetivo de reduzir riscos e garantir o funcionamento adequado do sistema de acompanhamento de atividades físicas de idosos.

#

## Integrante 1 - Brenda Leal

**TF1: Cadastro com dados inválidos**
- Modo de falha: O sistema permite cadastro com dados incompletos ou inválidos.
- Ação: Teste de validação de formulário.
- Teste: Inserir campos vazios e dados inválidos para verificar bloqueio. 

**TF2: Idade do idoso não validada**
- Modo de falha: Sistema aceita idades incoerentes (ex: negativas).
- Ação: Teste de validação de regras.
- Descrição sucinta do teste: Inserir idades inválidas e verificar rejeição.

**TF3: Duplicação de cadastro**
- Modo de falha: Mesmo usuário pode ser cadastrado mais de uma vez.
- Ação: Teste de unicidade.
- Teste: Tentar cadastrar com mesmo CPF/email.

**TF4: Falha no login**
- Modo de falha: Usuário válido não consegue acessar.
- Ação: Teste de autenticação.
- Teste: Login com credenciais corretas e incorretas.

**TF5: Sessão expira incorretamente**
- Modo de falha: Sistema desloga usuário inesperadamente.
- Ação: Teste de sessão.
- Teste: Permanecer logado por tempo prolongado.

#

## Integrante 2 - Douglas Simões

**TF6: Exercícios não são exibidos**
- Modo de falha: Planos não aparecem para usuários.
- Ação: Teste de integração.
- Teste: Cadastrar plano e verificar exibição.

**TF7: Vídeos não carregam**
- Modo de falha: Conteúdo multimídia não é exibido.
- Ação: Teste de mídia.
- Teste: Acessar vídeos em diferentes dispositivos.

**TF8: Conteúdo errado exibido**
- Modo de falha: Exercícios incorretos são mostrados.
- Ação: Teste funcional.
- Teste: Validar correspondência entre plano e usuário.

**TF9: Falha ao atualizar plano**
- Modo de falha: Alterações não são salvas.
- Ação: Teste de persistência.
- Teste: Editar plano e recarregar página.

**TF10: Exclusão incorreta de planos**
- Modo de falha: Plano errado é removido.
- Ação: Teste de exclusão.
- Teste: Excluir e verificar impacto.

#

## Integrante 3 - Eduardo Lopes

**TF11: Registro de atividade não salvo**
- Modo de falha: Atividade realizada não é registrada.
- Ação: Teste de banco de dados.
- Teste: Registrar e verificar armazenamento.

**TF12: Registro duplicado**
- Modo de falha: Sistema registra atividade mais de uma vez.
- Ação: Teste de repetição.
- Teste: Enviar múltiplos cliques.

**TF13: Dados inconsistentes**
- Modo de falha: Informações exibidas não batem com banco.
- Ação: Teste de consistência.
- Teste: Comparar dados front/back-end.

**TF14: Histórico não atualizado**
- Modo de falha: Novos dados não aparecem.
- Ação: Teste de atualização.
- Teste: Atualizar e verificar tela.

**TF15: Perda de dados**
- Modo de falha: Dados desaparecem após uso.
- Ação: Teste de persistência.
- Teste: Reiniciar sistema e validar dados.

#

## Integrante 4 - Eduardo Luciano

**TF16: Acesso não autorizado**
- Modo de falha: Usuário acessa dados restritos.
- Ação: Teste de autorização.
- Teste: Acessar áreas sem permissão.

**TF17: Falha na criptografia**
- Modo de falha: Dados trafegam sem segurança.
- Ação: Teste de segurança.
- Teste: Verificar uso de HTTPS.

**TF18: Senhas fracas aceitas**
- Modo de falha: Sistema aceita senha insegura.
- Ação: Teste de validação.
- Teste: Criar senha simples.

**TF19: Exposição de dados sensíveis**
- Modo de falha: Dados aparecem sem proteção.
- Ação: Teste de segurança.
- Teste: Verificar logs e respostas.

**TF20: Sessão não expira**
- Modo de falha: Usuário permanece logado indefinidamente.
- Ação: Teste de sessão.
- Teste: Inatividade prolongada.

#

## Integrante 5 - Enã de Araújo

**TF21: Lentidão no carregamento**
- Modo de falha: Sistema demora para responder.
- Ação: Teste de desempenho.
- Teste: Medir tempo de resposta.

**TF22: Travamento do sistema**
- Modo de falha: Sistema congela durante uso.
- Ação: Teste de carga.
- Teste: Simular múltiplos acessos.

**TF23: Erro em dispositivos móveis**
- Modo de falha: Sistema não funciona corretamente no celular.
- Ação: Teste responsivo.
- Teste: Acessar em diferentes telas.

**TF24: Incompatibilidade de navegador**
- Modo de falha: Sistema falha em navegadores diferentes.
- Ação: Teste cross-browser.
- Teste: Testar Chrome, Edge, etc.

**TF25: Interface confusa**
- Modo de falha: Usuário não entende como usar.
- Ação: Teste de usabilidade.
- Teste: Observar usuários executando tarefas.

#

## Integrante 6 - Henrique de Medeiros

**TF26: Notificações não enviadas**
- Modo de falha: Usuário não recebe lembretes.
- Ação: Teste de notificação.
- Teste: Configurar e verificar envio.

**TF27: Notificações duplicadas**
- Modo de falha: Usuário recebe mensagens repetidas.
- Ação: Teste de repetição.
- Teste: Monitorar envios.

**TF28: Falha na comunicação familiar**
- Modo de falha: Dados não são compartilhados corretamente.
- Ação: Teste de sincronização.
- Teste: Acessar com múltiplos usuários.

**TF29: Erro ao cadastrar profissional**
- Modo de falha: Profissional não consegue se registrar.
- Ação: Teste funcional.
- Teste: Simular cadastro completo.

**TF30: Sistema indisponível**
- Modo de falha: Sistema fica fora do ar.
- Ação: Teste de disponibilidade.
- Teste: Monitorar uptime.
