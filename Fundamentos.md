# Fundamentos do Conecta+

[Início](Home)

## Objetivo e evolução da proposta

O Conecta+ organiza organizações, comissões e o ciclo de reuniões: convite, participação, presença, ata, votação e histórico individual. A proposta inicial estudou Google Calendar, Google Meet e Microsoft Teams. Mantemos como referências o calendário para localizar compromissos, a seleção explícita de participantes e o acesso direto ao encontro. O app não realiza videoconferência nem cria automaticamente salas Google Meet. Tarefas e anotações independentes citadas na proposta inicial não são tratadas como funções entregues nesta homolog.

A análise original e a identidade visual permanecem no repositório: [avaliação de mercado](https://github.com/Conecta-IFSP/DOCUMENTATION/blob/50383b6cd1da8084a5a6ca88634dfa42df4b9d92/1%20-%20PropostaInicial/Avalia%C3%A7%C3%A3o%20de%20Utiliza%C3%A7%C3%A3o%20Atual%20e%20Softwares%20Equivalentes%20no%20Mercado.docx) e [identidade visual](https://github.com/Conecta-IFSP/DOCUMENTATION/blob/50383b6cd1da8084a5a6ca88634dfa42df4b9d92/1%20-%20PropostaInicial/Topico3.pdf). Esses anexos são registros da proposta, não comprovação de comportamento de versões atuais dos produtos comparados. Não há evidência anexada suficiente para declarar uma nova pesquisa de usabilidade com participantes.

## Arquitetura implementada

O frontend é escrito em TypeScript/TSX, com React Native e Expo Router. React Native é um framework, não a linguagem. Estilos são definidos por StyleSheet e tokens em src/constants/theme.ts; NativeWind não consta das dependências atuais. O módulo api centraliza fetch e credenciais. No servidor, NestJS organiza controllers, services, DTOs, guardas e models Mongoose sobre MongoDB. Express é o adaptador HTTP.

```mermaid
flowchart LR
 A[Componentes React Native / Expo Router] --> B[api: fetch]
 B -->|HTTP JSON / multipart| C[NestJS: guardas e ValidationPipe]
 C --> D[Controllers e Services]
 D --> E[Mongoose / MongoDB]
 D --> F[GridFS: anexos]
 D --> G[Nodemailer / SMTP]
 D --> H[Google OAuth e tokeninfo]
```

ValidationPipe usa whitelist=true e transform=true: campos sem decoradores são descartados; isso não equivale a rejeitar todo campo desconhecido. ApiKeyGuard compara X-API-Key com API_ACCESS_TOKEN por timingSafeEqual. JWT dura uma hora; JwtAuthGuard confirma assinatura, expiração e conta ativa no banco, utilizando o tipo atual. API_ACCESS_TOKEN incluído no cliente não substitui autorização por usuário.

## Versões do projeto

A coluna resolvida foi lida de package-lock.json da revisão, e a declarada vem de package.json. Não confundimos SDK do Expo, versão do app e versão do sistema operacional. A tabela do FRONTEND foi atualizada em 26/11/2026 a partir do commit 0e09f40 (inclui as atualizações do Expo SDK 58 e a biblioteca react-native-webview, usada pelo manual offline); a do BACKEND foi conferida na mesma data e não mudou.


### FRONTEND

| Dependência | Declarada | Resolvida no lockfile |
| --- | --- | --- |
| @expo-google-fonts/poppins | ^0.4.1 | 0.4.1 |
| @react-native-community/datetimepicker | 9.2.1 | 9.2.1 |
| @react-native-google-signin/google-signin | ^16.1.5 | 16.1.5 |
| @react-native-vector-icons/ionicons | ^14.0.0 | 14.0.0 |
| expo | ~58.0.26 | 58.0.26 |
| expo-asset | ~58.0.21 | 58.0.21 |
| expo-auth-session | ~58.0.19 | 58.0.19 |
| expo-build-properties | ~58.0.12 | 58.0.12 |
| expo-clipboard | ~58.0.4 | 58.0.4 |
| expo-constants | ~58.0.15 | 58.0.16 |
| expo-dev-client | ~58.0.21 | 58.0.21 |
| expo-document-picker | ~58.0.5 | 58.0.5 |
| expo-file-system | ~58.0.14 | 58.0.14 |
| expo-font | ~58.0.11 | 58.0.12 |
| expo-linear-gradient | ~58.0.4 | 58.0.4 |
| expo-linking | ~58.0.17 | 58.0.17 |
| expo-local-authentication | ~58.0.3 | 58.0.3 |
| expo-print | ~58.0.9 | 58.0.9 |
| expo-router | ~58.0.32 | 58.0.32 |
| expo-secure-store | ~58.0.3 | 58.0.3 |
| expo-sharing | ~58.0.23 | 58.0.23 |
| expo-splash-screen | ~58.0.14 | 58.0.14 |
| expo-status-bar | ~58.0.5 | 58.0.5 |
| expo-system-ui | ~58.0.7 | 58.0.7 |
| react | 19.3.0 | 19.3.0 |
| react-dom | 19.3.0 | 19.3.0 |
| react-hook-form | ^7.90.0 | 7.90.0 |
| react-native | 0.88.1 | 0.88.1 |
| react-native-gesture-handler | ~3.3.0 | 3.3.0 |
| react-native-keyboard-controller | 1.22.7 | 1.22.7 |
| react-native-reanimated | 4.7.1 | 4.7.1 |
| react-native-safe-area-context | ~5.11.1 | 5.11.1 |
| react-native-screens | ~4.30.1 | 4.30.1 |
| react-native-web | ^0.21.4 | 0.21.4 |
| react-native-webview | 14.0.1 | 14.0.1 |
| react-native-worklets | 0.13.0 | 0.13.0 |
| @types/react | ~19.3.0 | 19.3.0 |
| eslint | ^9.39.1 | 9.39.5 |
| eslint-config-expo | ~58.0.4 | 58.0.4 |
| typescript | ~6.0.3 | 6.0.3 |

### BACKEND

| Dependência | Declarada | Resolvida no lockfile |
| --- | --- | --- |
| @nestjs/common | ^12.0.1 | 12.0.1 |
| @nestjs/config | ^12.0.0 | 12.0.0 |
| @nestjs/core | ^12.0.1 | 12.0.1 |
| @nestjs/jwt | ^12.0.1 | 12.0.1 |
| @nestjs/mongoose | ^12.0.0 | 12.0.0 |
| @nestjs/platform-express | ^12.0.1 | 12.0.1 |
| bcrypt | ^6.0.0 | 6.0.0 |
| class-transformer | ^0.5.1 | 0.5.1 |
| class-validator | ^0.15.1 | 0.15.1 |
| mongoose | ^9.9.5 | 9.9.5 |
| nodemailer | ^10.0.10 | 10.0.10 |
| reflect-metadata | ^0.2.2 | 0.2.2 |
| rxjs | ^7.8.1 | 7.8.2 |
| @nestjs/cli | ^12.0.0 | 12.0.0 |
| @nestjs/mau | ^0.2.6 | 0.2.6 |
| @nestjs/schematics | ^12.0.0 | 12.0.0 |
| @nestjs/testing | ^12.0.1 | 12.0.1 |
| @types/bcrypt | ^6.0.0 | 6.0.0 |
| @types/express | ^5.0.0 | 5.0.6 |
| @types/node | ^24.0.0 | 24.13.3 |
| @types/nodemailer | ^8.0.2 | 8.0.2 |
| @types/supertest | ^7.0.0 | 7.2.1 |
| @vitest/coverage-v8 | ^4.1.2 | 4.1.11 |
| oxlint | ^1.58.0 | 1.82.0 |
| prettier | ^3.4.2 | 3.9.6 |
| source-map-support | ^0.5.21 | 0.5.21 |
| supertest | ^7.0.0 | 7.2.2 |
| typescript | ^6.0.2 | 6.0.3 |
| vitest | ^4.1.2 | 4.1.11 |

O ambiente desta revisão usa Windows, Node.js 24.14.0 e npm 11.14.1. MongoDB local de testes: 8.3. A versão do servidor de produção não é inferida da versão do driver. O lockfile do backend contém ferramentas transitivas que pedem Node ^22.22.3, ^24.15.0 ou >=26.0.0; o ambiente 24.14.0 emitiu aviso de engine. Os resultados efetivamente obtidos estão em [Validacao-e-testes](Validacao-e-testes).

Os alvos da disciplina são Android e iOS. O registro de testes da equipe informa iPhone 14/iOS 27.2 e emulador Pixel 6/Android 15 API 35 para a Ajuda; isso não certifica todos os módulos nesses dispositivos. app.json fixa orientação portrait, supportsTablet=true e userInterfaceStyle=automatic. Não existe, no app.json revisado, declaração própria de mínimo Android/iOS; não atribuímos versões mínimas sem conferir o binário e sua configuração nativa.

## Configuração e integrações

| Variável/chave | Função |
| --- | --- |
| MONGODB_URI | Endereço de conexão no backend; não publicar credenciais. |
| PORT | Porta HTTP; padrão 3000. |
| JWT_SECRET | Assinatura do JWT; obrigatória no servidor. |
| API_ACCESS_TOKEN / EXPO_PUBLIC_API_ACCESS_TOKEN | Chave exigida pelo guard e enviada pelo cliente. |
| EXPO_PUBLIC_API_URL | URL da API; o cliente ajusta localhost para host do Expo quando aplicável. |
| FRONTEND_URL | Origem CORS adicional, callback web e base do link de presença. |
| MAIL_HOST, MAIL_PORT, MAIL_USER, MAIL_PASS, MAIL_FROM | SMTP; porta padrão587 e secure=true na465. Auth usa transporte JSON se ausente; presença por EMAIL recusa configuração ausente. |
| GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GOOGLE_ANDROID_CLIENT_ID, GOOGLE_IOS_CLIENT_ID | Configuração OAuth por fluxo/plataforma. |
| ROOT_USER_NAME, ROOT_USER_EMAIL, ROOT_USER_PASSWORD | Criação inicial do ADMIN_SISTEMA se não existir administrador nem o mesmo e-mail. |
| conecta_mais_token | JWT no SecureStore nativo; localStorage na web. |
| conecta_mais_tema | claro/escuro/sistema; SecureStore nativo, localStorage web. |
| conecta_retorno_presenca | Retorno ao link após login, validade30min; SecureStore nativo, sessionStorage web. |

## Padrão de interface e programação

TelaComCabecalho agrupa cabeçalho, área rolável, RefreshControl quando aoAtualizar é fornecido e rodapé KeyboardStickyView quando usado. FundoGradiente organiza autenticação, porém seu rodapé e sua rolagem têm comportamento próprio; não afirmamos que todos os problemas de teclado foram resolvidos. Botao, CampoTexto, FaixaAviso, Confirmacao, FolhaInferior e Sanfona são componentes reutilizados. React Hook Form controla formulários; validação do servidor continua obrigatória.

Componentes/classes usam PascalCase; funções e métodos camelCase em português; campos persistidos usam majoritariamente snake_case; constantes usam UPPER_SNAKE_CASE. DTO separa contrato HTTP do schema de persistência. Um erro de rede preserva a distinção entre falha e resultado vazio. O tema é aplicado imediatamente em selecionarTema(), gravado em PATCH /usuarios/me e revertido visualmente se a API falhar.

## Padrão documental

Cada área reúne UC, RF e SD com o mesmo sufixo. IDs CON abrangem contas e configurações nesta edição consolidada; a organização substitui a distribuição antiga de páginas. Cada RF usa os dez campos do slide9 da revisão. Casos de uso são objetivos de atores; guardas não são desenhadas como objetivos. Classes do domínio e DTOs usam tipos reais. Datas no banco são Date/BSON; em JSON são strings ISO. Relações embutidas são composição; referência a outro documento não é herança. O modelo relacional é uma representação lógica explicitamente mapeada ao MongoDB.

## Requisitos não funcionais

Não usamos “condições normais” nem tempos não medidos como resultado aprovado. Os critérios abaixo são verificáveis; onde não há evidência, o estado permanece pendente.

| ID | Característica e critério | Verificação / situação |
| --- | --- | --- |
| RNF-GER-01 | Privacidade: respostas de usuário não incluem senha_hash nem hashes temporários; respostas de votação não incluem votos individuais de terceiros. | Inspecionar JSON e testes de acesso/votação; há cobertura automatizada parcial. |
| RNF-GER-02 | Integridade concorrente: duas confirmações da mesma entrada ou voto não geram duplicação; alteração desatualizada de equipe/ata retorna conflito. | Integração de presença e testes de regras; voto possui teste unitário do filtro, não ensaio de carga. |
| RNF-GER-03 | Portabilidade: login, comissão, reunião, presença, ata, votação e exportação permanecem utilizáveis em Android e iOS. | Roteiro manual nos dispositivos identificados, teclado aberto/fechado e temas; validação integral pendente. |
| RNF-GER-04 | Legibilidade: a 360x640 e 390x844, com escala de fonte100% e 130%, campos, mensagens e ação principal não se sobrepõem nem ficam inacessíveis por rolagem. | Critério de aceitação para teste manual, sem declarar aprovado por compilação. |
| RNF-GER-05 | Reprodutibilidade: npm ci, build/typecheck, lint e testes completam com código0 em cópia limpa e versões registradas. | Backend executado; frontend npm ci falhou por lockfile inconsistente, apesar das demais verificações após instalação alternativa. |
| RNF-GER-06 | Persistência: dados confirmados permanecem após reiniciar cliente e servidor usando a mesma base; migração não exige reset. | Roteiro com base de teste e backup; não executado nesta revisão. |
| RNF-GER-07 | Interoperabilidade: CSV UTF-8 com BOM mantém acentos, aspas e quebras; células externas não iniciam fórmula interpretável. | Testes de csvRelatorioIndividual executados; abertura em planilhas alvo ainda deve ser conferida. |
| RNF-GER-08 | Uso offline da Ajuda: conteúdo embutido, expansão e pesquisa funcionam sem rede; o manual em PDF é exibido dentro do aplicativo, a partir de arquivos empacotados, também sem rede. | Registro manual da equipe para Ajuda, com cenário modo avião; o manual offline aguarda nova execução em aparelho (ver Validação e testes); restante do app depende da API. |
| RNF-GER-09 | Segurança de distribuição: segredos do servidor não integram código cliente nem Wiki; conexões públicas usam HTTPS. | Revisão de configuração e implantação; URL local HTTP não comprova HTTPS em produção. |

## Catálogo completo de endpoints

Rotas de apoio, como seleção de organização e candidatos, complementam os casos de uso sem criar páginas próprias. Nesta tabela a assinatura é do controller; a coluna Serviço preserva a chamada efetivamente escrita no controller.

| HTTP | Caminho | Método | Delegação |
| --- | --- | --- | --- |
| POST | /auth/login | AuthController.login(loginDto) | AuthService.login(loginDto) |
| POST | /auth/verificar-cadastro | AuthController.verificarCadastro(dto) | AuthService.verificarCadastro(dto) |
| POST | /auth/recuperar-conta | AuthController.recuperarConta(recuperarContaDto) | AuthService.solicitarRecuperacao(recuperarContaDto) |
| POST | /auth/verificar-recuperacao | AuthController.verificarRecuperacao(dto) | AuthService.verificarRecuperacao(dto) |
| POST | /auth/redefinir-senha | AuthController.redefinirSenha(redefinirSenhaDto) | AuthService.redefinirSenha(redefinirSenhaDto) |
| GET | /auth/google/callback | AuthController.callbackGoogle(code, state, res) | Redirecionamento HTTP realizado pelo próprio controller. |
| GET | /auth/google/callback-web | AuthController.callbackGoogleWeb(code, state, res) | Redirecionamento HTTP realizado pelo próprio controller. |
| POST | /auth/google | AuthController.loginComGoogle(dto) | AuthService.loginComGoogle(dto) |
| GET | /comissoes/minhas/:organizacaoId | ComissoesController.listarMinhas(organizacaoId, req) | ComissoesService.listarMinhas(organizacaoId, req.usuario.sub) |
| GET | /comissoes/organizacoes | ComissoesController.listarOrganizacoes(req) | ComissoesService.listarOrganizacoes(req.usuario.sub) |
| GET | /comissoes/organizacoes/:id/membros | ComissoesController.listarMembrosDisponiveis(id, req) | ComissoesService.listarMembrosDisponiveis(id, req.usuario.sub) |
| POST | /comissoes | ComissoesController.criar(dto, req) | ComissoesService.criar(dto, req.usuario.sub) |
| GET | /comissoes | ComissoesController.listar(req, organizacaoId) | ComissoesService.listar(req.usuario.sub, organizacaoId) |
| GET | /comissoes/:id | ComissoesController.buscarPorId(id, req) | ComissoesService.buscarPorId(id, req.usuario.sub) |
| PATCH | /comissoes/:id | ComissoesController.atualizar(id, dto, req) | ComissoesService.atualizar(id, dto, req.usuario.sub) |
| DELETE | /comissoes/:id | ComissoesController.remover(id, req) | ComissoesService.remover(id, req.usuario.sub) |
| POST | /comissoes/:id/membros | ComissoesController.adicionarMembro(id, dto, req) | ComissoesService.adicionarMembro(id, dto, req.usuario.sub) |
| PATCH | /comissoes/:id/membros/:usuarioId | ComissoesController.atualizarMembro(id, usuarioId, dto, req) | ComissoesService.atualizarMembro(id, usuarioId, dto.papel, req.usuario.sub) |
| PATCH | /comissoes/:id/responsavel | ComissoesController.definirResponsavel(id, dto, req) | ComissoesService.definirResponsavel(id, dto.usuario_id, req.usuario.sub) |
| DELETE | /comissoes/:id/membros/:usuarioId | ComissoesController.removerMembro(id, usuarioId, req) | ComissoesService.removerMembro(id, usuarioId, req.usuario.sub) |
| GET | /notificacoes | NotificacoesController.listar(req) | NotificacoesService.listar(req.usuario.sub) |
| PATCH | /notificacoes/:id/lida | NotificacoesController.ler(id, req) | NotificacoesService.ler(id, req.usuario.sub) |
| POST | /organizacoes | OrganizacoesController.criar(createOrganizacaoDto, requisicao) | OrganizacoesService.criar(createOrganizacaoDto, requisicao.usuario.sub) |
| GET | /organizacoes | OrganizacoesController.listar(requisicao, busca) | OrganizacoesService.listar(requisicao.usuario.tipo, requisicao.usuario.sub, busca) |
| GET | /organizacoes/:id | OrganizacoesController.buscarPorId(id, requisicao) | OrganizacoesService.buscarPorId(id, requisicao.usuario.sub) |
| PATCH | /organizacoes/:id | OrganizacoesController.atualizar(id, updateOrganizacaoDto) | OrganizacoesService.atualizar(id, updateOrganizacaoDto) |
| DELETE | /organizacoes/:id | OrganizacoesController.remover(id) | OrganizacoesService.remover(id) |
| POST | /organizacoes/entrar | OrganizacoesController.entrarComCodigo(entrarDto, requisicao) | OrganizacoesService.entrarComCodigo(entrarDto.codigo, requisicao.usuario.sub) |
| POST | /organizacoes/:id/codigo | OrganizacoesController.gerarNovoCodigo(id, requisicao) | OrganizacoesService.gerarNovoCodigo(id, requisicao.usuario.sub) |
| DELETE | /organizacoes/:id/membros/:usuarioId | OrganizacoesController.removerMembro(id, usuarioId, requisicao) | OrganizacoesService.removerMembro(id, usuarioId, requisicao.usuario.sub) |
| PATCH | /organizacoes/:id/membros/:usuarioId | OrganizacoesController.atualizarStatusMembro(id, usuarioId, updateStatusDto, requisicao) | OrganizacoesService.atualizarStatusMembro(id, usuarioId, updateStatusDto, requisicao.usuario.sub) |
| PATCH | /organizacoes/:id/membros/:usuarioId/papel | OrganizacoesController.alterarPapelMembro(id, usuarioId, updatePapelDto, requisicao) | OrganizacoesService.alterarPapelMembro(id, usuarioId, updatePapelDto, requisicao.usuario.sub) |
| POST | /organizacoes/:id/convites | OrganizacoesController.convidarMembro(id, convidarDto, requisicao) | OrganizacoesService.convidarMembro(id, convidarDto, requisicao.usuario.sub) |
| PATCH | /organizacoes/:id/convite | OrganizacoesController.responderConvite(id, responderDto, requisicao) | OrganizacoesService.responderConvite(id, requisicao.usuario.sub, responderDto) |
| GET | /presencas/:id/gestao | PresencasController.gestao(id, req) | PresencasService.gestao(id, req.usuario.sub) |
| POST | /presencas/:id/link | PresencasController.gerar(id, req) | PresencasService.gerar(id, req.usuario.sub) |
| DELETE | /presencas/:id/link | PresencasController.revogar(id, req) | PresencasService.revogar(id, req.usuario.sub) |
| GET | /presencas/:id/acesso | PresencasController.consultar(id, dto, req) | PresencasService.consultar(id, dto.codigo, req.usuario.sub) |
| POST | /presencas/:id/acesso | PresencasController.registrar(id, dto, req) | PresencasService.registrar(id, dto, req.usuario.sub) |
| POST | /presencas/:id/enviar | PresencasController.enviar(id, dto, req) | PresencasService.enviar(id, dto, req.usuario.sub) |
| PATCH | /presencas/:id/horarios/:usuarioId | PresencasController.corrigir(id, alvo, dto, req) | PresencasService.corrigir(id, alvo, dto, req.usuario.sub) |
| GET | /presencas/:id/historico | PresencasController.historico(id, req) | PresencasService.historico(id, req.usuario.sub) |
| GET | /relatorios/individual | RelatoriosController.individual(req, filtros) | RelatoriosService.individual(req.usuario.sub, filtros) |
| GET | /reunioes | ReunioesController.listar(req, de, ate, comissaoId) | ReunioesService.listar(req.usuario.sub, { de, ate, comissao_id: comissaoId, }) |
| POST | /reunioes | ReunioesController.criar(dto, req) | ReunioesService.criar(dto, req.usuario.sub) |
| GET | /reunioes/atas/pendentes | ReunioesController.atasPendentes(req) | ReunioesService.atasPendentes(req.usuario.sub) |
| GET | /reunioes/:id | ReunioesController.buscarPorId(id, req) | ReunioesService.buscarPorId(id, req.usuario.sub) |
| PATCH | /reunioes/:id | ReunioesController.atualizar(id, dto, req) | ReunioesService.atualizar(id, dto, req.usuario.sub) |
| PATCH | /reunioes/:id/convite | ReunioesController.responderConvite(id, dto, req) | ReunioesService.responderConvite(id, dto.aceito, req.usuario.sub) |
| POST | /reunioes/:id/entrada | ReunioesController.marcarEntrada(id, req) | ReunioesService.marcarEntrada(id, req.usuario.sub) |
| POST | /reunioes/:id/saida | ReunioesController.marcarSaida(id, req) | ReunioesService.marcarSaida(id, req.usuario.sub) |
| PATCH | /reunioes/:id/presencas/:usuarioId | ReunioesController.atualizarPresenca(id, usuarioId, dto, req) | ReunioesService.atualizarPresenca(id, usuarioId, dto.situacao, req.usuario.sub) |
| GET | /reunioes/:id/lista-presenca | ReunioesController.gerarListaPresenca(id, req) | ReunioesService.gerarListaPresenca(id, req.usuario.sub) |
| POST | /reunioes/:id/anexos | ReunioesController.adicionarAnexo(id, arquivo, req) | ReunioesService.adicionarAnexo(id, arquivo, req.usuario.sub) |
| GET | /reunioes/:id/anexos/:anexoId | ReunioesController.baixarAnexo(id, anexoId, req) | ReunioesService.abrirAnexo(id, anexoId, req.usuario.sub) |
| DELETE | /reunioes/:id/anexos/:anexoId | ReunioesController.removerAnexo(id, anexoId, req) | ReunioesService.removerAnexo(id, anexoId, req.usuario.sub) |
| PATCH | /reunioes/:id/ata | ReunioesController.salvarAta(id, dto, req) | ReunioesService.salvarAta(id, dto, req.usuario.sub) |
| POST | /reunioes/:id/ata/publicar | ReunioesController.publicarAta(id, dto, req) | ReunioesService.publicarAta(id, dto, req.usuario.sub) |
| POST | /reunioes/:id/ata/reprovar | ReunioesController.reprovarAta(id, dto, req) | ReunioesService.reprovarAta(id, dto, req.usuario.sub) |
| POST | /reunioes/:id/ata/nova | ReunioesController.refazerAta(id, req) | ReunioesService.refazerAta(id, req.usuario.sub) |
| POST | /reunioes/:id/ata/aprovar | ReunioesController.aprovarAta(id, dto, req) | ReunioesService.aprovarAta(id, dto.versao, req.usuario.sub) |
| POST | /reunioes/:id/votacoes | ReunioesController.abrirVotacao(id, dto, req) | ReunioesService.abrirVotacao(id, dto, req.usuario.sub) |
| POST | /reunioes/:id/votacoes/:votacaoId/votos | ReunioesController.votar(id, votacaoId, dto, req) | ReunioesService.votar(id, votacaoId, dto.opcao, req.usuario.sub) |
| POST | /reunioes/:id/votacoes/:votacaoId/encerrar | ReunioesController.encerrarVotacao(id, votacaoId, req) | ReunioesService.encerrarVotacao(id, votacaoId, req.usuario.sub) |
| GET | /sistema/status | SistemaController.status() | SistemaService.status() |
| GET | /sistema/sobre | SistemaController.sobre() | SistemaService.sobre() |
| GET | /sistema/relatorios | SistemaController.relatorios() | SistemaService.relatorios() |
| POST | /sistema/reset | SistemaController.reset(requisicao, dto) | SistemaService.reset(requisicao.usuario.sub, dto.senha) |
| POST | /sistema/popular-teste | SistemaController.popularDadosDeTeste() | SistemaService.popularDadosDeTeste() |
| POST | /usuarios | UsuariosController.criar(createUsuarioDto) | UsuariosService.criar(createUsuarioDto) |
| GET | /usuarios | UsuariosController.listar() | UsuariosService.listar() |
| GET | /usuarios/me | UsuariosController.buscarMeuPerfil(requisicao) | UsuariosService.buscarPorId(requisicao.usuario.sub) |
| PATCH | /usuarios/me | UsuariosController.atualizarMeuPerfil(requisicao, atualizarPerfilDto) | UsuariosService.atualizarPerfil(requisicao.usuario.sub, atualizarPerfilDto) |
| POST | /usuarios/me/email/solicitar | UsuariosController.solicitarAlteracaoEmail(requisicao, dto) | AuthService.solicitarAlteracaoEmail(requisicao.usuario.sub, dto.email) |
| POST | /usuarios/me/email/confirmar | UsuariosController.confirmarAlteracaoEmail(requisicao, dto) | AuthService.confirmarAlteracaoEmail(requisicao.usuario.sub, dto.email, dto.codigo) |
| PATCH | /usuarios/me/senha | UsuariosController.alterarMinhaSenha(requisicao, alterarSenhaDto) | UsuariosService.alterarSenha(requisicao.usuario.sub, alterarSenhaDto) |
| GET | /usuarios/:id | UsuariosController.buscarPorId(id) | UsuariosService.buscarPorId(id) |
| PATCH | /usuarios/:id | UsuariosController.atualizar(id, updateUsuarioDto) | UsuariosService.atualizar(id, updateUsuarioDto) |
| DELETE | /usuarios/:id | UsuariosController.remover(id) | UsuariosService.remover(id) |
