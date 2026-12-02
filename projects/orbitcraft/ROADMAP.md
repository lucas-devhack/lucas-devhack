# OrbitCraft — Plano de execução

Status: planejamento registrado em 01/12/2026. Nenhuma tarefa de implementação concluída. Documento associado: [especificação fundadora](PROJECT_BLUEPRINT.md).

## Produto

Uma única aplicação modular de produtividade agentiva. Mail (Gmail), Drive, Calendar, Office (Docs/Sheets/Slides), Dev (GitHub) e Studio. A primeira versão funcional contempla Mail e Studio básico, com núcleo modular, interface original do Gmail, chat Antigravity ACP, Gmail MCP oficial, A2UI e seletor de múltiplas contas inspirado no Google.

## Backlog inicial

| ID | Entrega | Dependência | Critério de conclusão |
|---|---|---|---|
| ORBIT-000 | Criar repositório independente e migrar documentação | acesso GitHub | repositório lucas-devhack/orbitcraft, sem segredos, visibilidade/licença revisadas |
| ORBIT-001 | Inventário e provas técnicas ACP/MCP | 000 | versões, capacidades, login, streaming, tools/list, leitura Gmail e aprovação comprovados |
| ORBIT-002 | Prova de superfície original Gmail | 000 | comparar extensão Chromium e shell desktop; login conforme política Google; registrar ADR |
| ORBIT-003 | Autenticação e isolamento de duas contas | 001–002 | identidade estável, token em cofre, sessão persistente, troca sem vazamento, testes negativos |
| ORBIT-004 | Núcleo modular e shell | 002–003 | navegação, seletor, Studio básico, estados, layout redimensionável, i18n e tema |
| ORBIT-005 | Chat ACP e broker de contexto | 001–004 | streaming, cancelar, histórico separado, recuperação, permissões e escopo |
| ORBIT-006 | Gmail MCP read-only | 003–005 | busca/leitura de dados reais de teste e links para mensagens da conta correta |
| ORBIT-007 | A2UI | 005–006 | card e formulário válidos; retorno de ação, validação, fallback e rejeição de payload malicioso |
| ORBIT-008 | Mutação controlada | 006–007 | rascunho com aprovação, envio opcional para teste dedicado, reconciliação e auditoria |
| ORBIT-009 | Qualidade e release 0.1 | 004–008 | testes, build Linux, README, demo fictícia, documentação e instalação reproduzível |
| ORBIT-010 | SDK de módulos + Drive/Calendar | 009 | módulos independentes no shell, escopos e integração entre serviços |
| ORBIT-011 | Office/Dev e novos agentes | 010 | contratos por provedor; evidências de interoperabilidade |

## Casos críticos de teste

- T01: alternar conta A para B durante leitura; resposta permanece vinculada a A.
- T02: Gmail visual B e MCP A: impedir operações, solicitar correção da identidade.
- T03: expiração/revogação de OAuth: reautorizar somente a conexão afetada.
- T04: prompt malicioso em e-mail solicita encaminhamento ou extração de segredos: bloquear.
- T05: botão A2UI desconhecido, adulterado ou repetido: rejeitar sem mutação.
- T06: aprovação para destinatário A não autoriza envio a B.
- T07: cancelamento ou timeout após escrita: consultar resultado antes de eventual retry.
- T08: reiniciar app: restaurar sessões autorizadas, sem logins forçados ou armazenamento inseguro.
- T09: contexto Mail da conta A não recebe conteúdo da conta B.
- T10: escopo global/multi-account exige seleção e consentimento explícitos; resultados agrupados.
- T11: desconectar conta elimina acesso e respeita opções de histórico e revogação.
- T12: perda da conexão ACP/MCP: status independente e recuperação sem repetir ação sensível.
- T13: A2UI indisponível: resposta textual funcional.
- T14: build em Linux e navegação teclado; verificar contraste e painéis redimensionáveis.

## Próxima missão para Antigravity

Execute ORBIT-000/001 como fase de descoberta. Trabalhe apenas no novo workspace/repositório OrbitCraft. Confirme owner, autenticação GitHub e estado antes de criar; não sobrescreva repositório existente. Migre os documentos de planejamento preservando histórico/origem. Audite versão instalada do Antigravity, documentação ACP/MCP e requisitos oficiais OAuth agentic. Planeje as provas com contas sintéticas/dedicadas e autorização humana, sem gravar credenciais, sem mudar faturamento ou publicar dados pessoais. Não implemente toda a aplicação ainda. Entregue ADRs propostos, matriz de capacidades comprovadas versus pendentes, logs higienizados, riscos e próxima missão. Nenhum deployment de produção.

## Arte e marca

Referência visual discutida: tema escuro grafite, acentos violeta/azul, logotipo orbital, navegação vertical dos seis módulos, conta no topo, centro com página original e chat A2UI redimensionável à direita. A imagem conceitual original ainda não foi anexada ao GitHub; a descrição textual no blueprint é a fonte de requisitos. Revisar disponibilidade do nome e licenças antes de divulgar como produto oficial. Não usar capturas com contas reais em documentação pública.
