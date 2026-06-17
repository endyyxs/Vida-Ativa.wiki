---

# Modelagem por Partição de Equivalência (PE)

A técnica de Partição de Equivalência foi aplicada para identificar classes de entrada válidas e inválidas, reduzindo a quantidade de testes necessários sem comprometer a cobertura funcional.

## PE – Campos Obrigatórios (TF16)

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| PE1 | Partição válida | Nome e data preenchidos | Nome="Maria Silva"; Data="17/06/2026" | Cadastro realizado com sucesso |
| PE2 | Partição inválida | Nome vazio | Nome=""; Data="17/06/2026" | Exibir mensagem de nome obrigatório |
| PE3 | Partição inválida | Data vazia | Nome="Maria Silva"; Data="" | Exibir mensagem de data obrigatória |

## PE – Login (TF6)

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| PE4 | Credenciais válidas | Usuário e senha corretos | Usuario="idoso01"; Senha="Senha123" | Login realizado com sucesso |
| PE5 | Usuário inválido | Usuário inexistente | Usuario="abc"; Senha="Senha123" | Acesso negado |
| PE6 | Senha inválida | Senha incorreta | Usuario="idoso01"; Senha="123" | Acesso negado |

## PE – Upload de Vídeo (TF2)

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| PE7 | Arquivo válido | MP4 suportado | Video.mp4 | Upload realizado com sucesso |
| PE8 | Arquivo inválido | Formato não suportado | Video.exe | Upload rejeitado |
| PE9 | Arquivo corrompido | Arquivo danificado | VideoCorrompido.mp4 | Upload rejeitado |

---

# Modelagem por Análise de Valor Limite (BVA)

A técnica de Análise de Valor Limite foi utilizada para validar entradas próximas aos limites permitidos pelo sistema.

## BVA – Tempo de Execução do Exercício (TF11)

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| B1 | Abaixo do mínimo permitido | [0,9] | Tempo=9 | Exibir erro |
| B2 | Limite inferior válido | 10 | Tempo=10 | Aceitar valor |
| B3 | Acima do limite inferior | 11 | Tempo=11 | Aceitar valor |
| B4 | Abaixo do limite superior | 29 | Tempo=29 | Aceitar valor |
| B5 | Limite superior válido | 30 | Tempo=30 | Aceitar valor |
| B6 | Acima do máximo permitido | [31,+∞] | Tempo=31 | Exibir erro |

## BVA – Tempo de Sessão (TF18)

Tempo máximo configurado para sessão: 60 minutos.

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| B7 | Abaixo do limite | 59 | Sessão=59 min | Usuário permanece logado |
| B8 | Limite válido | 60 | Sessão=60 min | Logout automático |
| B9 | Acima do limite | 61 | Sessão=61 min | Logout automático |

## BVA – Pesquisa por Paciente (TF22)

Quantidade máxima de caracteres permitida: 50.

| ID | Descrição | Valores | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| B10 | Abaixo do limite | 49 caracteres | Nome com 49 caracteres | Pesquisa realizada |
| B11 | Limite válido | 50 caracteres | Nome com 50 caracteres | Pesquisa realizada |
| B12 | Acima do limite | 51 caracteres | Nome com 51 caracteres | Exibir erro |

---

# Modelagem por Tabela de Decisão

A tabela de decisão foi utilizada para verificar todas as combinações possíveis das condições avaliadas.

## Tabela de Decisão – Campos Obrigatórios (TF16)

| ID | Nome Preenchido | Data Preenchida | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| TD1 | V | V | Nome="Maria"; Data="17/06/2026" | Cadastro realizado |
| TD2 | F | V | Nome=""; Data="17/06/2026" | Exibir erro de nome obrigatório |
| TD3 | V | F | Nome="Maria"; Data="" | Exibir erro de data obrigatória |
| TD4 | F | F | Nome=""; Data="" | Exibir erro dos dois campos |

## Tabela de Decisão – Controle de Acesso (TF5)

| ID | Usuário Autenticado | Perfil Profissional | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| TD5 | V | V | Profissional autenticado | Permitir edição |
| TD6 | V | F | Paciente autenticado | Bloquear edição |
| TD7 | F | V | Usuário não autenticado | Bloquear acesso |
| TD8 | F | F | Usuário não autenticado | Bloquear acesso |

## Tabela de Decisão – Login (TF6)

| ID | Usuário Existe | Senha Correta | Caso de Teste | Resultado Esperado |
|---|---|---|---|---|
| TD9 | V | V | Usuário válido e senha correta | Login realizado |
| TD10 | V | F | Usuário válido e senha incorreta | Acesso negado |
| TD11 | F | V | Usuário inexistente | Acesso negado |
| TD12 | F | F | Usuário inexistente e senha incorreta | Acesso negado |

---

# Ambiente de Teste

Os testes foram executados em ambiente controlado para validação dos requisitos funcionais e não funcionais.

| Item | Configuração |
|---|---|
| Sistema Operacional | Windows 11 |
| Navegador | Google Chrome |
| Processador | Intel Core i5 ou equivalente |
| Memória RAM | 8 GB |
| Conexão de Rede | 50 Mbps |
| Plataforma | Aplicação Web e Mobile |

---

# Métricas de Qualidade

As métricas de qualidade foram definidas de forma verificável e mensurável.

| Atributo | Meta | Critério de Aceitação |
|---|---|---|
| Desempenho | Carregamento em até 3 segundos | 95% das páginas dentro do limite |
| Disponibilidade | Sistema operacional durante os testes | 99% das execuções sem falha |
| Usabilidade | Cadastro concluído sem auxílio | 90% dos usuários concluem a tarefa |
| Confiabilidade | Persistência dos registros | 100% dos dados salvos corretamente |
| Segurança | Controle de acesso | 100% dos acessos indevidos bloqueados |
| Integridade dos Dados | Sincronização entre plataformas | 100% das informações consistentes |
| Backup | Recuperação dos dados | 100% dos backups restaurados com sucesso |

---