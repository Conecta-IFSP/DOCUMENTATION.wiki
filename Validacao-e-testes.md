# Validação, testes e limitações

[Início](Home)

## Execução de 13/11/2026

Ambiente: Windows, Node 24.14.0, npm 11.14.1; cópias separadas dos commits de referência. Nenhuma ação de reset foi executada contra dados do aplicativo.

| Verificação | Resultado | Limite da evidência |
| --- | --- | --- |
| Backend npm ci --ignore-scripts | Concluído, com aviso de engine em dependências de ferramenta | Não equivale à instalação em todos os ambientes. |
| Backend npm run build / npm run lint | Aprovados | Compilação e análise estática. |
| Backend npm test | 213 testes aprovados em 15 arquivos | Testes unitários com mocks; não comprovam interface ou carga real. |
| Frontend npm ci --ignore-scripts | Falhou: @emnapi/core e @emnapi/runtime1.11.3 ausentes do lockfile | Instalação limpa não reproduzível neste ambiente. |
| Frontend npm install --ignore-scripts --package-lock=false | Concluído na cópia de validação | Não alterou o lockfile; não substitui correção de reprodutibilidade. |
| Frontend npm run typecheck / npm run lint | Aprovados após instalação alternativa | Resultados limitados ao ambiente preparado. |
| Frontend node --test tests/*.test.cjs | 18 testes aprovados | Ajuda5, horários4, relatório4, sessão5. |

## Integração com MongoDB isolado

Os scripts de relatório individual e de presença/notificações foram executados com sucesso em bancos temporários separados dos dados do aplicativo. O relatório utilizou MongoDB na porta 27020; o script de presença utiliza a porta 27019. A primeira tentativa de presença falhou por ausência do serviço nessa porta; após iniciar a instância isolada, a execução passou. Os scripts criam e removem suas próprias bases de teste. Estes resultados comprovam os cenários dos scripts, sem validar entrega real de e-mail ou interface nativa.

## Cobertura por área

| Área | Evidência automatizada | Complemento manual necessário |
| --- | --- | --- |
| Contas | auth.service.spec.ts, auth.controller.spec.ts, usuarios*.spec.ts; sessão no frontend | SMTP real, login Google em binário nativo, teclado, troca de senha em outro dispositivo. |
| Organizações | organizacoes*.spec.ts | Dois administradores alterando vínculo; nomes longos; confirmar exclusão. |
| Comissões | comissoes*.spec.ts | Troca de responsável, equipe extensa e comissão legada sem responsável. |
| Reuniões/presença | reunioes.regras.spec.ts, anexos.spec.ts, atas-presencas.spec.ts | Fuso horário, dia inteiro, download real, gesto de atualizar, entrada/saída em dois aparelhos. |
| Atas | atas-presencas.spec.ts e regras de reunião | Comparação visual, biometria, PDF, aprovação por mais de uma conta. |
| Votações | votacoes.spec.ts:9 testes | Confirmação do voto, resultado após encerramento e atualização em dois aparelhos. |
| Relatório/link/avisos | scripts de integração Mongo e testes CSV/PDF de utilitário | Impressão/compartilhamento no aparelho, SMTP e deep link em binário instalado. |
| Manual | busca-ajuda.test.cjs:5 testes e registro manual da equipe | Não extrapolar execução da Ajuda para certificação do restante do app. |

## Registro manual da equipe — Ajuda

Preservamos abaixo o registro publicado em DOCUMENTATION/main, revisão 50383b6. A execução foi registrada pela equipe, não repetida nesta revisão. Os IDs CT-MAN históricos se referem aos RF-MAN da pasta original, preservados no link da fonte.

## 3. Casos de Teste

| ID | Requisito | Pré-condições | Passos | Resultado esperado | Resultado obtido |
|---|---|---|---|---|---|
| CT-MAN-01 | RF-MAN-01 (Ação, itens 1 e 3), RNF-MAN-01 | Sem sessão ativa, na tela Entrar. | Tocar em "Precisa de ajuda?". | A tela Ajuda abre sem pedir login, rola até Conta e acesso e mostra aberta a pergunta "Esqueci minha senha. O que faço?". | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-02 | RF-MAN-01 (Ação, itens 1 e 2) | Com sessão ativa. | Tocar no avatar, depois em Ajuda, na seção Suporte do Perfil. | A tela Ajuda abre com os 7 tópicos e todas as perguntas fechadas. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-03 | RF-MAN-01 (Ação, item 5) | Tela Ajuda aberta. | Tocar em uma pergunta; tocar nela de novo. | A resposta abre (texto ou passos numerados) e depois fecha. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-04 | RF-MAN-01 (Ação, itens 6 e 7) | Tela Ajuda aberta. | Digitar "VOTACAO" no campo Buscar. | A tela mostra "7 perguntas encontradas" e só o tópico Votação, com as suas 7 perguntas: a busca ignora acentos e maiúsculas e também procura no título do tópico. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-05 | RF-MAN-01 (Ação, item 7) | Tela Ajuda aberta. | Digitar uma palavra inexistente, por exemplo "xyzabc". | Aparecem "Nenhuma pergunta encontrada." e a orientação para consultar o manual completo. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-06 | RF-MAN-01 (Ação, item 7) | Busca com texto digitado. | Tocar em "Limpar busca". | Os 7 tópicos voltam a ser exibidos. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-07 | RNF-MAN-02 | Aparelho em modo avião. | Abrir a Ajuda, abrir uma resposta e buscar "senha". | A tela exibe os 7 tópicos, a resposta abre, e a busca mostra "4 perguntas encontradas", todas do tópico Conta e acesso, sem nenhuma mensagem de erro de conexão. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-08 | RNF-MAN-06 | Tela Ajuda aberta, com uma conta que não é responsável por nenhuma comissão. | Rolar até o tópico Reuniões e localizar a pergunta "Como agendo uma reunião?". | A pergunta exibe o selo "Responsável" e continua visível e pode ser aberta. Em toda a tela, 9 perguntas exibem o selo. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-09 | RF-MAN-02 (Ação, itens 1 a 3 e 5), RNF-MAN-03 | Tela Ajuda aberta, aparelho com internet. | Rolar até o fim e tocar em "Ver manual completo (PDF)". | O navegador abre o manual no GitHub, e o aplicativo continua na tela Ajuda ao voltar. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-10 | RF-MAN-02 (Ação, item 4) | Aparelho sem internet. | Tocar em "Ver manual completo (PDF)". | O navegador mostra a própria mensagem de falta de conexão; ao voltar, o aplicativo continua na tela Ajuda. | Aprovado em 13/11/2026, no iPhone, via Expo Go. |
| CT-MAN-11 | RNF-MAN-04 | Arquivo publicado na `main`. | Executar `pdfinfo Manual-do-Usuario-Conecta.pdf`. | Todas as páginas em A4. | Aprovado em 13/11/2026: 27 páginas de 594.96 × 841.92 pt (A4). |
| CT-MAN-12 | RNF-MAN-07 | Aplicativo aberto em um Android (aparelho ou emulador) e em um iPhone. | Executar CT-MAN-01 a CT-MAN-04 e CT-MAN-09 em cada aparelho. | Mesmo comportamento nos dois sistemas. | Aprovado em 13/11/2026: CT-MAN-01 a CT-MAN-04 e CT-MAN-09 aprovados no iPhone 14 (iOS 27.2) e no emulador Pixel 6 (Android 15, API 35), via Expo Go, com o mesmo comportamento. |
| CT-MAN-13 | RNF-MAN-08, RNF-MAN-09 | FRONTEND na branch `homolog`. | Executar `node --test tests/*.test.cjs`. | Todos os testes aprovados, incluindo os 5 da busca da Ajuda. | Aprovado em 13/11/2026: 18 testes, 0 falhas, incluindo os 5 da busca da Ajuda. |

---


[Fonte do registro](https://github.com/Conecta-IFSP/DOCUMENTATION/blob/50383b6cd1da8084a5a6ca88634dfa42df4b9d92/4%20-%20Incremento3/manual-de-utilizacao/7%20-%20testes-manual-de-utilizacao.md).

## Roteiro comum de aceitação ainda pendente

| ID | Pré-condições e passos | Esperado / situação |
| --- | --- | --- |
| CT-GER-01 | Android e iOS;360x640/390x844;fonte100%/130%;abrir teclado em login/cadastro/reunião. | Campo focado, erro e ação principal acessíveis sem sobreposição. Pendente de execução integral. |
| CT-GER-02 | Duas contas na mesma reunião;uma aceita convite ou altera presença, outra retorna do segundo plano. | Atualizar sem perder dados digitados; conferir divergências entre foco, polling e gesto. Pendente. |
| CT-GER-03 | Interromper rede durante gravação e restaurar;consultar resultado antes de repetir. | Mensagem compreensível, sem duplicar registro. Pendente no dispositivo. |
| CT-GER-04 | Banco de teste com dados antigos;reiniciar frontend/backend sem reset. | Vínculos, reuniões, atas e relatórios preservados. Pendente. |
| CT-GER-05 | Pessoa não convidada obtém link;convidado usa link revogado e novo. | Não convidado recusado;antigo inválido;novo só registra na janela. Cobertura de API por integração; UI nativa pendente. |
| CT-GER-06 | Gerar CSV/PDF de várias reuniões, nomes longos e presença sem saída. | Não cortar textos, não fabricar duração, logo correta e CSV legível. Utilitários testados; QA nativo pendente. |

## Limitações e divergências conhecidas

- A lista de presença usa compartilhamento de texto. Não confundir com os PDFs da ata e do relatório individual.
- A confirmação biométrica é local e depende de proteção cadastrada; a API não recebe atestado biométrico.
- A mudança de senha não revoga globalmente JWTs emitidos; a saída implementada é local no cliente.
- O prazo da ata é armazenado e exibido, mas avaliarAta() não bloqueia por expiração.
- Retirar usuário da organização pode deixar comissão sem responsável; os fluxos de comissão permitem regularização, mas não há transferência automática nesse caminho.
- Reset não limpa notificacoes. Exclusão de organização remove comissões sem uma transação que inclua todas as reuniões/anexos.
- Avisos são internos ao aplicativo, sem push em segundo plano. Alguns avisos históricos continuam visíveis após resolução; a tela orienta consultar o estado atual.
- O login tem rodapé fora do KeyboardAwareScrollView e rolagem condicionada ao teclado. Não declarar responsividade integral comprovada.
- Não há limite de espera explícito no fetch central do cliente.
- Proteção por API key não torna secreta uma chave embarcada no aplicativo.
- Os testes executados não incluem ensaio de desempenho, disponibilidade em produção ou todos os fluxos em Android/iOS.

## Critério de registro

Resultado esperado não é resultado obtido. Casos ainda não executados permanecem pendentes. A documentação descreve as restrições existentes mesmo quando diferentes de uma melhoria sugerida; correção de texto não equivale a correção de código.
