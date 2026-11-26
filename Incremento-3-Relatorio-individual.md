# Incremento 3 — Relatório individual

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo geral de dados](Modelo-de-dados)

**Revisão de 26/11/2026.** Escopo: consulta e exportação do relatório do próprio usuário. Código integrado às branches homolog: backend `99b6b4f` e frontend `a53acce`. As mudanças de atas, votação, autenticação e presença realizadas pela equipe foram preservadas.

## Objetivo e ator

O participante consulta suas participações confirmadas, suas organizações e comissões atuais e exporta os dados em PDF ou CSV. O relatório não é uma lista de todos os convidados e não é um certificado de presença física.

| Ator | Papel neste módulo |
| --- | --- |
| Usuário comum autenticado | Conta ativa do tipo USUARIO. Consulta e exporta somente seus próprios dados. Pode ser membro, administrador de organização ou responsável de comissão; esses papéis não concedem acesso ao relatório alheio. |

ADMIN_SISTEMA não acessa esta rota, conforme UsuarioComumGuard. Não há necessidade de duplicar o ator por cada papel de organização: o objetivo e a permissão deste módulo são iguais.

## Casos de uso

![Casos de uso do relatório](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-rel-unico.svg)

| Caso | Objetivo | Ator | Requisito / sequência |
| --- | --- | --- | --- |
| UC-REL-01 | Consultar relatório individual | Usuário comum | RF-REL-01 / SD-REL-01 |
| UC-REL-02 | Exportar relatório em PDF | Usuário comum | RF-REL-02 / SD-REL-02 |
| UC-REL-03 | Exportar relatório em CSV | Usuário comum | RF-REL-03 / SD-REL-03 |

A consulta carregada é pré-condição da exportação. Não usamos uma relação include para representar a ordem em que o usuário toca os botões: exportar reutiliza o resultado já carregado, sem executar outra consulta HTTP.

## Requisitos funcionais

Campos do formulário: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais.

### RF-REL-01 — Consultar relatório individual

| Campo | Especificação |
| --- | --- |
| Função | Consultar relatório individual. |
| Descrição | Exibir participações confirmadas e vínculos atuais do titular da sessão. |
| Entradas | JWT em Authorization: Bearer; X-API-Key; parâmetros opcionais de e ate em ISO 8601. A interface oferece Todo período, Este mês e Este ano. Não recebe ID de outra pessoa. |
| Origem | Usuário comum, pela TelaRelatorioIndividual. A consulta acontece ao receber foco, alterar o período, tocar Atualizar relatório ou arrastar a lista para baixo no aplicativo nativo. |
| Saída | JSON com usuario, gerada_em, periodo, vinculos, resumo e reunioes, especificados no dicionário de transporte abaixo. |
| Destino | TelaRelatorioIndividual. Os dados alimentam os contadores, vínculos, cartões de reuniões e exportações. |
| Ação | Executar o procedimento REL-CONSULTA abaixo, por GET /relatorios/individual. RelatoriosController.individual(req, filtros) passa req.usuario.sub a RelatoriosService.individual(). |
| Pré-condição | API key e JWT válidos, conta existente, ativa e diferente de ADMIN_SISTEMA. |
| Pós-condição | Dados da consulta exibidos. Sem participações, apresenta mensagem de histórico vazio e mantém os vínculos atuais e a exportação disponíveis. |
| Efeitos colaterais | Não grava relatório nem modifica presenças. Uma falha remove o resultado anterior da tela, mostra a mensagem e permite nova tentativa. A camada de sessão trata 401 encerrando a sessão. |

**Procedimento REL-CONSULTA**

1. A função `consultaRelatorio(periodo, agora)` não envia datas em Todo período. Em Este mês, usa o primeiro dia do mês local; em Este ano, o primeiro dia do ano local. O fim é o início do dia seguinte ao atual. Converte os limites com `toISOString()` e `encodeURIComponent()`.
2. `carregar()` incrementa `pedido.current`, limpa resultado/erros anteriores e chama `api()`. Ao receber a resposta, só aplica o resultado se o número do pedido ainda for o atual. Sair da tela invalida o pedido pendente. Assim uma resposta lenta de um filtro antigo não substitui a mais recente.
3. ApiKeyGuard verifica a chave da API. JwtAuthGuard valida o JWT e a conta; UsuarioComumGuard recusa ADMIN_SISTEMA. RelatorioIndividualDto usa IsOptional e IsISO8601 com strict: true. A ValidationPipe remove parâmetros não declarados; enviar usuario_id não altera o titular.
4. O serviço converte de/ate em Date. Recusa data inválida ou de maior ou igual a ate com 400. Verifica ObjectId válido e consulta `usuarios.findById(usuarioId).select('nome email ativo').lean().exec()`. Conta ausente/inativa recebe 401.
5. Define `geradaEm = new Date()`. Consulta `organizacoes` com status igual a APROVADA e `membros.$elemMatch` exigindo, no mesmo integrante, usuario_id igual à sessão e status igual a APROVADO. Considera ObjectId e string legada. Seleciona nome e membros; ordena `{nome: 1, _id: 1}`. Projeta somente id, nome e papel do titular.
6. Consulta `comissoes` com ativo igual a true, organizacao_id pertencente às organizações obtidas e membros.usuario_id igual ao titular. Seleciona nome, organizacao_id e membros; ordena `{nome: 1, _id: 1}`. Devolve somente id, nome, organização e papel do titular. O período não restringe vínculos atuais.
7. Consulta `reunioes` com situacao igual a AGENDADA, inicio menor ou igual a geradaEm e, quando informados, inicio maior ou igual a de e menor que ate. `participantes.$elemMatch` exige ID do titular, presenca.situacao igual a CONFIRMADA e presenca.entrada menor ou igual a geradaEm no mesmo participante.
8. Seleciona titulo, local, inicio, fim, dia_inteiro, comissao_id e participantes. `populate()` resolve nome da comissão e nome da organização. Ordena `{inicio: -1, _id: -1}`, usa `lean().exec()` e extrai apenas a presença do titular; os demais participantes nunca são enviados na resposta.
9. Calcula `Math.floor((saida.getTime() - entrada.getTime()) / 60000)` se a saída existe, é válida, não antecede a entrada e não é posterior à emissão. Caso contrário, minutos é null. Soma apenas durações válidas; não elimina sobreposição entre reuniões.
10. Projeta `saida_automatica = Boolean(presenca.saida_automatica && saida)`. É um dado registrado pelo módulo de reuniões da equipe. O relatório não cria essa saída: informa sua origem na tela, PDF e CSV. O total inclui esses intervalos e a tela avisa isso.
11. Retorna quantidade de reuniões, soma de minutos e quantidade de durações ausentes. Referências excluídas usam Comissão indisponível ou Organização indisponível. Perder o vínculo atual não apaga uma participação histórica confirmada.

### RF-REL-02 — Exportar relatório em PDF

| Campo | Especificação |
| --- | --- |
| Função | Exportar relatório em PDF. |
| Descrição | Produzir documento próprio com logo Conecta+, título Relatório Individual, identidade, período, vínculos atuais e informações de cada reunião. |
| Entradas | Objeto RelatorioIndividual carregado e formato pdf. |
| Origem | Usuário comum, botão Exportar PDF. |
| Saída | Documento para impressão ou arquivo PDF para compartilhamento, conforme a plataforma. |
| Destino | Janela de impressão no navegador/Expo Go; compartilhamento do sistema no aplicativo compilado. |
| Ação | Executar REL-PDF abaixo. A tela aguarda exportarRelatorioIndividual(relatorio, 'pdf'), trata rejeições no catch e libera a trava no finally. |
| Pré-condição | Consulta concluída, mesmo sem reuniões. Nenhuma exportação em andamento. O ambiente precisa oferecer impressão ou compartilhamento conforme o caminho escolhido. |
| Pós-condição | Documento disponibilizado ao recurso do sistema. A conclusão da chamada não comprova que o usuário salvou, imprimiu ou enviou o documento. |
| Efeitos colaterais | Arquivo temporário no cache quando gerado por printToFileAsync; janela adicional na web. Não grava no banco nem chama serviço remoto de geração de PDF. |

**Procedimento REL-PDF**

1. `travaExportacao.current` impede dois envios simultâneos. `exportando` desabilita exportações e filtro e mostra o estado de processamento.
2. `logoDoRelatorio()` usa `Asset.fromModule()` para a imagem incluída no app. No nativo, normaliza a URI local recebida do asset, aguarda `downloadAsync()` e lê `new File(uri).base64()`. Na web, fetch, Blob e FileReader produzem data URI. Uma falha interrompe a exportação.
3. `htmlRelatorioIndividual()` monta HTML/CSS próprios. Escapa &, <, >, aspas duplas e simples em conteúdo externo. Inclui logo base64, identidade, vínculos, resumo e cartões de reunião. Datas são exibidas no fuso do dispositivo, identificado no rodapé; horários ausentes não são inventados.
4. **Web:** `imprimirRelatorioWeb()` abre uma janela durante o clique; falha se o navegador bloquear. Escreve o HTML, aguarda `image.decode()` e `document.fonts.ready`, chama focus e print. Não imprime a interface do aplicativo.
5. **Expo Go:** `isRunningInExpoGo()` escolhe `Print.printAsync({html, width:595, height:842})`, preservando o fluxo de impressão adotado pela equipe. O texto de ajuda orienta Salvar como PDF.
6. **Aplicativo compilado:** verifica `Sharing.isAvailableAsync()`; aguarda `Print.printToFileAsync({html, width:595, height:842})`; passa **a URI retornada diretamente** a `Sharing.shareAsync()`, com mimeType application/pdf, UTI com.adobe.pdf e dialogTitle Exportar relatório individual.
7. Não usa File.move no caminho do relatório. Isso retira a operação que disparava a falha de permissão relatada. Rejeições assíncronas voltam ao catch da tela. O compartilhamento em hardware real ainda precisa de conferência após instalar a nova versão.
8. O CSS define A4 retrato, margens de 16 mm na vertical e 17 mm na horizontal, fontes de 10 pt no conteúdo, 8 pt nos rótulos/rodapé e 23 pt no título. O estilo de impressão reduz espaços verticais e evita dividir cartões quando cabem na página.

### RF-REL-03 — Exportar relatório em CSV

| Campo | Especificação |
| --- | --- |
| Função | Exportar relatório em CSV. |
| Descrição | Disponibilizar texto tabular para análise em planilha, distinguindo participações e vínculos atuais. |
| Entradas | RelatorioIndividual carregado e formato csv. |
| Origem | Usuário comum, botão Exportar CSV. |
| Saída | CSV UTF-8 com BOM, 19 colunas, separador ponto e vírgula e linhas CRLF. |
| Destino | Download do navegador ou compartilhamento do sistema no dispositivo. |
| Ação | Executar REL-CSV abaixo. Usa a mesma trava, catch e finally da exportação PDF. |
| Pré-condição | Consulta carregada e nenhuma exportação em andamento; no nativo, compartilhamento disponível. |
| Pós-condição | Download acionado ou arquivo entregue ao compartilhamento. Não comprova o salvamento pelo usuário. |
| Efeitos colaterais | URL Blob temporária na web ou arquivo CSV temporário no cache. Sem nova consulta HTTP ou escrita no banco. |

**Procedimento REL-CSV**

1. `csvRelatorioIndividual()` gera o cabeçalho e uma linha por participação. Em seguida acrescenta organizações e comissões atuais em linhas próprias, sem preencher horários fictícios. Se não houver nenhum registro, mantém identidade e período em uma linha informativa.
2. As colunas são: Usuário; E-mail; Gerado em (UTC); Período inicial (UTC); Período final exclusivo (UTC); Reunião; Organização; Comissão; Local; Início (UTC); Término (UTC); Dia inteiro; Entrada (UTC); Saída (UTC); Minutos registrados; Situação da presença; Tipo de registro; Papel no vínculo atual; Origem da saída.
3. Tipo de registro diferencia Participação, Organização atual e Comissão atual. Para contar reuniões na planilha, filtrar Participação. Origem da saída informa Automática no término previsto, Registrada ou Não registrada nas participações; não identifica se uma saída não automática foi feita pelo usuário ou corrigida pelo responsável.
4. `celulaCsv()` envolve cada valor em aspas e duplica aspas internas. null vira célula vazia. Prefixa apóstrofo quando o texto começa por sinal de fórmula (=, +, @, -), inclusive após espaços/BOM, ou por tabulação/quebra de linha. Mantém acentos, separadores e quebras de linha como conteúdo.
5. **Web:** cria Blob text/csv;charset=utf-8, URL temporária e elemento de download com nome relatorio-individual.csv. Remove o elemento e revoga a URL após 1 segundo.
6. **Nativo:** verifica `Sharing.isAvailableAsync()`, instancia `new File(Paths.cache, 'relatorio-individual-' + Date.now() + '.csv')`, chama create, **aguarda write(csv)** e só depois shareAsync. MIME text/csv e UTI public.comma-separated-values-text. Falha de escrita não compartilha arquivo parcial.

## Contrato HTTP e exceções

`GET {EXPO_PUBLIC_API_URL}/relatorios/individual?de=...&ate=...`. A URL-base é configuração do ambiente, não um endereço fixo dentro do requisito. Corpo da requisição: ausente. Cabeçalhos de sessão e API key são incluídos por `api()`.

| Condição | Resultado |
| --- | --- |
| JWT/API key ausente ou inválido; sessão expirada; conta inexistente/inativa | 401 |
| Conta ADMIN_SISTEMA | 403 |
| Data fora do ISO válido ou período invertido/igual | 400 |
| Nenhuma participação no período | 200 com reunioes vazio; vínculos continuam independentes do período |
| Servidor anterior sem vinculos | Cliente mantém histórico e informa que vínculos estão indisponíveis nessa versão |
| Falha de rede ou erro da API | Mensagem na tela; permite Atualizar relatório, sem apresentar dados anteriores como atuais |

### Dicionário de transporte

Objetos de resposta são calculados. Datas Date do backend viram strings ISO 8601 no JSON. Nenhuma nova coleção é criada.

| Campo | Tipo no cliente | Conteúdo e restrições |
| --- | --- | --- |
| usuario.nome, usuario.email | string | Identidade do titular, sem senha/hash ou identidade de terceiros. |
| gerada_em | string ISO | Instante da consulta no servidor. Não é recalculado ao exportar. |
| periodo.de, periodo.ate | string ISO ou null | Limites sobre inicio da reunião: inclusivo e exclusivo, respectivamente. |
| vinculos | objeto opcional | Servidor atual sempre o retorna; cliente tolera ausência para atualização gradual. |
| vinculos.organizacoes[] | {id:string, nome:string, papel: ADMIN ou MEMBRO} | Organizações aprovadas com vínculo aprovado do titular. |
| vinculos.comissoes[] | {id:string, nome:string, organizacao_id:string, organizacao:string, papel: RESPONSAVEL ou MEMBRO} | Comissões ativas das organizações autorizadas em que o titular participa. |
| resumo.reunioes | number inteiro >=0 | Número de participações retornadas. |
| resumo.minutos_registrados | number inteiro >=0 | Soma dos minutos válidos, incluindo saídas automáticas registradas. Não elimina sobreposição. |
| resumo.registros_sem_duracao | number inteiro >=0 | Quantidade de participações com minutos=null. |
| reunioes[].reuniao_id | string | ID existente da reunião, sem novo identificador de relatório. |
| reunioes[].titulo, comissao, organizacao | string | Título e nomes atuais das referências; indicação de indisponível se referência foi excluída. |
| reunioes[].local | string ou null | Local informado ou null quando ausente/vazio. |
| reunioes[].inicio, fim, entrada | string ISO | Horários previstos e entrada registrada. |
| reunioes[].saida | string ISO ou null | Saída persistida, inclusive automática. O serviço do relatório não preenche uma saída ausente. |
| reunioes[].saida_automatica | boolean opcional | Verdadeiro se há saída marcada como automática na presença. Campo opcional apenas para compatibilidade do cliente. |
| reunioes[].dia_inteiro | boolean | Indicação do agendamento de dia inteiro. |
| reunioes[].minutos | number inteiro >=0 ou null | Diferença válida truncada em minutos; null distingue ausência/inconsistência de zero minuto. |

## Classes, módulos e dicionário de operações

Componentes React e módulos de funções são identificados pelos estereótipos. Não são classes de domínio inventadas. `RelatorioIndividual` e `ParticipacaoIndividual` são tipos TypeScript de transporte. O retorno do controller/serviço é inferido pelo TypeScript; no diagrama, ResultadoIndividual nomeia descritivamente a estrutura acima, não declara uma classe adicional no código.

```mermaid
classDiagram
 class TelaRelatorioIndividual {
  <<component>>
  periodo: PeriodoRelatorio
  relatorio: RelatorioIndividual ou null
  pedido: RefObject~number~
  travaExportacao: RefObject~boolean~
  carregar() Promise~void~
  exportar(formato: pdf ou csv) Promise~void~
 }
 class api {
  <<module>>
  api(caminho: string, metodo: string, corpo: unknown) Promise~Resultado~
 }
 class RelatoriosController {
  relatorios: RelatoriosService
  individual(req: RequisicaoAutenticada, filtros: RelatorioIndividualDto) Promise~ResultadoIndividual~
 }
 class RelatorioIndividualDto {
  de: string opcional
  ate: string opcional
 }
 class RelatoriosService {
  usuarios: Model~UsuarioDocument~
  organizacoes: Model~OrganizacaoDocument~
  comissoes: Model~ComissaoDocument~
  reunioes: Model~ReuniaoDocument~
  individual(usuarioId: string, filtros: RelatorioIndividualDto) Promise~ResultadoIndividual~
 }
 class Model {
  <<library>>
  findById(id: ObjectId ou string) Query
  find(filtro: FilterQuery) Query
 }
 class Query {
  <<library>>
  select(campos: string) Query
  sort(ordem: object) Query
  populate(opcoes: object) Query
  lean() Query
  exec() Promise
 }
 class utilRelatorio {
  <<module>>
  consultaRelatorio(periodo: PeriodoRelatorio, agora: Date) string
  htmlRelatorioIndividual(r: RelatorioIndividual, logo: string) string
  csvRelatorioIndividual(r: RelatorioIndividual) string
  celulaCsv(valor: string ou number ou null) string
  dataRelatorio(data: string ou null) string
  horasRelatorio(minutos: number) string
  periodoRelatorio(r: RelatorioIndividual) string
 }
 class exportarRelatorioIndividual {
  <<module>>
  exportarRelatorioIndividual(r: RelatorioIndividual, formato: pdf ou csv) Promise~void~
  logoDoRelatorio() Promise~string~
  imprimirRelatorioWeb(r: RelatorioIndividual) Promise~void~
 }
 class Print {
  <<library>>
  printAsync(options: PrintOptions) Promise~void~
  printToFileAsync(options: FilePrintOptions) Promise~FilePrintResult~
 }
 class Sharing {
  <<library>>
  isAvailableAsync() Promise~boolean~
  shareAsync(uri: string, options: SharingOptions) Promise~void~
 }
 class File {
  <<library>>
  uri: string
  create() void
  write(texto: string) Promise~void~
  base64() Promise~string~
 }
 class Asset {
  <<library>>
  uri: string
  localUri: string ou null
  fromModule(id: number) Asset
  downloadAsync() Promise~Asset~
 }
 class Expo {
  <<library>>
  isRunningInExpoGo() boolean
 }
 class pdf {
  <<module>>
  pdfPelaImpressao() boolean
 }
 TelaRelatorioIndividual ..> api
 TelaRelatorioIndividual ..> utilRelatorio
 TelaRelatorioIndividual ..> exportarRelatorioIndividual
 TelaRelatorioIndividual ..> pdf
 api ..> RelatoriosController : HTTP
 RelatoriosController ..> RelatorioIndividualDto
 RelatoriosController --> RelatoriosService : serviço injetado
 RelatoriosService --> Model : modelos injetados
 Model ..> Query : consulta
 exportarRelatorioIndividual ..> utilRelatorio
 exportarRelatorioIndividual ..> Print
 exportarRelatorioIndividual ..> Sharing
 exportarRelatorioIndividual ..> File
 exportarRelatorioIndividual ..> Asset
 exportarRelatorioIndividual ..> Expo
```

| Elemento | O que representa e faz |
| --- | --- |
| TelaRelatorioIndividual | Componente funcional; controla período, carregamento, erros e trava de exportação. useFocusEffect atualiza ao voltar para a aba; RefreshControl atende ao gesto nativo. |
| api | Módulo de transporte HTTP. Recebe caminho, método com padrão GET e corpo opcional; retorna resultado discriminado por ok. |
| RelatoriosController | Classe NestJS. Recebe DTO e sessão e delega a individual() sem aceitar titular na URL. |
| RelatorioIndividualDto | Classe de entrada. de/ate opcionais validados antes do controller. |
| RelatoriosService | Classe NestJS. Consulta as quatro coleções e monta a projeção pessoal e os totais. |
| Model / Query | Classes da biblioteca Mongoose, não métodos declarados nos schemas de domínio. Encadeiam filtro, seleção, população de referência, ordenação e execução. |
| utilRelatorio | Arquivo de funções puras de filtro, formatação, HTML e CSV. Não acessa o banco ou dispositivo. |
| exportarRelatorioIndividual | Módulo que escolhe web/Expo Go/binário, prepara logo e chama os recursos de impressão, arquivo e compartilhamento. |
| Print / Sharing / File / Asset / Expo | APIs das bibliotecas Expo instaladas; não são serviços HTTP externos. Paths.cache aponta para o cache da aplicação. |
| pdf.pdfPelaImpressao | Função existente do módulo compartilhado, usada somente para mostrar ajuda da impressão. O relatório não chama entregarPdf(), que atende outros módulos. |

`Window`, `Document`, `HTMLImageElement`, `FontFaceSet`, `FileReader`, `Blob` e `URL` são APIs do navegador utilizadas na alternativa web. As operações são open/write/close, decode, ready, readAsDataURL, createObjectURL/revokeObjectURL e print. Não são classes de domínio persistidas.

## Diagramas de sequência

### SD-REL-01 — Consultar

```mermaid
sequenceDiagram
 autonumber
 actor U as Usuário comum
 participant T as TelaRelatorioIndividual
 participant A as api
 participant C as RelatoriosController
 participant S as RelatoriosService
 participant MU as Model de Usuario
 participant MO as Model de Organizacao
 participant MC as Model de Comissao
 participant MR as Model de Reuniao
 U->>T: solicitar consulta ou alterar período
 T->>T: carregar()
 T->>A: api(caminho)
 Note over A,C: HTTP GET. API key, JWT, guardas e DTO precedem o controller
 A->>C: individual(req, filtros)
 C->>S: individual(req.usuario.sub, filtros)
 S->>MU: findById(usuarioId)
 Note over S,MU: select("nome email ativo").lean().exec()
 MU-->>S: usuário
 S->>MO: find(filtroOrganizacoes)
 Note over S,MO: select("nome membros").sort(ordemNomes).lean().exec()
 MO-->>S: organizações aprovadas do titular
 S->>MC: find(filtroComissoes)
 Note over S,MC: select("nome organizacao_id membros").sort(ordemNomes).lean().exec()
 MC-->>S: comissões ativas do titular
 S->>MR: find(filtroReunioes)
 Note over S,MR: select, populate dos nomes, sort por inicio e _id, lean e exec
 MR-->>S: reuniões com presença confirmada do titular
 Note over S: Projeta os próprios dados e calcula minutos conforme REL-CONSULTA
 S-->>C: resultado calculado
 C-->>A: HTTP 200 e JSON
 A-->>T: resultado ok e dados
 alt número da resposta ainda atual
  T-->>U: exibir vínculos, totais e reuniões
 else outro pedido iniciado ou saída da tela
  Note over T: ignora resposta antiga
 end
```

Os aliases filtroOrganizacoes, filtroComissoes e filtroReunioes abreviam os objetos literais descritos nos passos 5, 6 e 7 de REL-CONSULTA. ordemNomes é `{nome:1,_id:1}`; ordem das reuniões é `{inicio:-1,_id:-1}`. O encadeamento retorna uma Query; a resposta apresentada corresponde à Promise de exec(), não à execução imediata de find(). Se qualquer guarda/validação recusar o pedido, a sequência de consulta não prossegue e retorna o status da tabela de exceções.

### SD-REL-02 — Exportar PDF

```mermaid
sequenceDiagram
 actor U as Usuário comum
 participant T as TelaRelatorioIndividual
 participant E as exportarRelatorioIndividual
 participant H as utilRelatorio
 participant X as Expo
 participant P as Print
 participant S as Sharing
 U->>T: tocar Exportar PDF
 T->>T: exportar("pdf")
 T->>E: exportarRelatorioIndividual(relatorio, "pdf")
 alt navegador
  E->>E: imprimirRelatorioWeb(relatorio)
  Note over E: window.open, logoDoRelatorio, htmlRelatorioIndividual, document.write, decode, fonts.ready, print
 else dispositivo nativo
  E->>E: logoDoRelatorio()
  Note over E: Asset.fromModule, downloadAsync e File.base64
  E->>H: htmlRelatorioIndividual(relatorio, logo)
  H-->>E: html
  E->>X: isRunningInExpoGo()
  X-->>E: ambiente
  alt Expo Go
   E->>P: printAsync(opcoesImpressao)
   P-->>E: conclusão ou rejeição
  else aplicativo compilado
   E->>S: isAvailableAsync()
   S-->>E: disponibilidade
   alt compartilhamento disponível
    E->>P: printToFileAsync(opcoesImpressao)
    P-->>E: objeto com uri
    E->>S: shareAsync(uri, opcoesPdf)
    S-->>E: conclusão ou rejeição
   else indisponível
    Note over E: lança Error com orientação ao usuário
   end
  end
 end
 E-->>T: Promise resolvida ou rejeitada
 Note over T: catch apresenta erro e finally libera a trava
 T-->>U: liberar botões e apresentar eventual erro
```

opcoesImpressao contém html, width:595 e height:842. opcoesPdf contém MIME/UTI/título descritos em REL-PDF. Todas as Promises de exportação são aguardadas. Compartilhar não muda dados da reunião.

### SD-REL-03 — Exportar CSV

```mermaid
sequenceDiagram
 actor U as Usuário comum
 participant T as TelaRelatorioIndividual
 participant E as exportarRelatorioIndividual
 participant H as utilRelatorio
 participant S as Sharing
 participant F as File
 U->>T: tocar Exportar CSV
 T->>T: exportar("csv")
 T->>E: exportarRelatorioIndividual(relatorio, "csv")
 alt navegador
  E->>H: csvRelatorioIndividual(relatorio)
  H-->>E: csv
  Note over E: Blob, createObjectURL, link.click e revokeObjectURL
 else dispositivo nativo
  E->>S: isAvailableAsync()
  S-->>E: disponibilidade
  alt disponível
   Note over E,F: new File(Paths.cache, nomeTemporario)
   E->>F: create()
   E->>H: csvRelatorioIndividual(relatorio)
   H->>H: celulaCsv(valor)
   H-->>E: csv
   E->>F: write(csv)
   F-->>E: gravação concluída ou rejeitada
   opt gravação concluída
    E->>S: shareAsync(arquivo.uri, opcoesCsv)
    S-->>E: conclusão ou rejeição
   end
  else indisponível
   Note over E: lança Error, sem criar ou compartilhar arquivo
  end
 end
 E-->>T: Promise resolvida ou rejeitada
 Note over T: catch apresenta erro e finally libera a trava
 T-->>U: liberar botões e apresentar eventual erro
```

opcoesCsv contém os valores MIME, UTI e título descritos em REL-CSV. Uma rejeição interrompe o caminho normal; não há compartilhamento de arquivo parcialmente escrito.

## Modelo relacional lógico e dicionário de persistência

O banco é MongoDB. O diagrama representa as relações necessárias à consulta; não propõe tabelas SQL nem uma migração. ORGANIZACAO_MEMBRO, COMISSAO_MEMBRO e PARTICIPANTE correspondem a elementos embutidos nos arrays dos documentos pais. Campos de presença aparecem agrupados em PARTICIPANTE para leitura; fisicamente estão em participante.presenca.

```mermaid
erDiagram
 USUARIO ||--o{ ORGANIZACAO_MEMBRO : possui
 ORGANIZACAO ||--o{ ORGANIZACAO_MEMBRO : contem
 ORGANIZACAO ||--o{ COMISSAO : possui
 COMISSAO ||--o{ COMISSAO_MEMBRO : contem
 USUARIO ||--o{ COMISSAO_MEMBRO : integra
 COMISSAO ||--o{ REUNIAO : agenda
 REUNIAO ||--o{ PARTICIPANTE : contem
 USUARIO ||--o{ PARTICIPANTE : participa
 USUARIO {
  ObjectId _id PK
  string nome
  string email
  boolean ativo
 }
 ORGANIZACAO {
  ObjectId _id PK
  string nome
  string status
 }
 ORGANIZACAO_MEMBRO {
  ObjectId organizacao_id PK, FK
  ObjectId usuario_id PK, FK
  string papel
  string status
 }
 COMISSAO {
  ObjectId _id PK
  ObjectId organizacao_id FK
  string nome
  boolean ativo
 }
 COMISSAO_MEMBRO {
  ObjectId comissao_id PK, FK
  ObjectId usuario_id PK, FK
  string papel
 }
 REUNIAO {
  ObjectId _id PK
  ObjectId comissao_id FK
  string titulo
  string local
  Date inicio
  Date fim
  boolean dia_inteiro
  string situacao
 }
 PARTICIPANTE {
  ObjectId reuniao_id PK, FK
  ObjectId usuario_id PK, FK
  Date entrada
  Date saida
  boolean saida_automatica
  string situacao_presenca
 }
```

### Entidades e atributos consultados

| Entidade lógica / coleção física | Significado dos campos utilizados e restrições da consulta |
| --- | --- |
| USUARIO / usuarios | _id identifica a conta; nome e email identificam o titular no resultado; ativo deve ser true. O tipo da conta é conferido pela autenticação/guarda. |
| ORGANIZACAO / organizacoes | _id identifica a instituição/grupo; nome é a denominação exibida; status precisa ser APROVADA para vínculo atual. O relatório não altera seu estado. |
| ORGANIZACAO_MEMBRO / organizacoes.membros[] | organizacao_id é a identificação lógica do documento pai, não campo duplicado no subdocumento. usuario_id referencia usuarios; papel é ADMIN ou MEMBRO; status precisa ser APROVADO para aparecer. O $elemMatch impede aproveitar a aprovação de outro integrante. |
| COMISSAO / comissoes | _id identifica a comissão; organizacao_id referencia a organização; nome é sua denominação; ativo precisa ser true para vínculo atual. Vínculos inacessíveis não são incluídos mesmo que conste um membro com o ID do titular. |
| COMISSAO_MEMBRO / comissoes.membros[] | comissao_id é identificação lógica do pai; usuario_id referencia usuarios; papel é RESPONSAVEL ou MEMBRO. O relatório lê o papel existente e não cria ou troca responsáveis. |
| REUNIAO / reunioes | _id identifica o encontro; comissao_id referencia a comissão. titulo e local descrevem o encontro; local ausente/vazio é projetado como null. inicio/fim são Date de agendamento; dia_inteiro informa modalidade. situacao precisa ser AGENDADA, inclusive em encontros passados, e inicio não pode estar no futuro da emissão. |
| PARTICIPANTE / reunioes.participantes[] | reuniao_id é identificação lógica do pai; usuario_id referencia usuarios. presenca pode estar ausente no banco; apenas CONFIRMADA com entrada até a emissão é elegível. entrada/saida são Date; saida pode estar ausente. saida_automatica é boolean opcional e sinaliza o encerramento automático da equipe. situacao_presenca representa presenca.situacao; não é campo físico separado. |

**Identificadores:** _id é ObjectId criado pelo driver/Mongoose quando o documento é criado sem ID informado. Tem 12 bytes, exibidos em 24 dígitos hexadecimais: 4 bytes de tempo, 5 de valor aleatório do processo e 3 de contador. O contador interno começa em valor aleatório, incrementa por ID no processo e circula em 24 bits; não é uma sequência global de negócio começando em 1. O relatório apenas lê os IDs existentes.

Vínculos e participantes não ganham um novo ID pelo relatório. O par pai/usuario_id indica identidade lógica no desenho; PK/FK nessa projeção não significa que exista índice composto ou chave estrangeira SQL garantindo a restrição no banco. Integridade é verificada nos serviços de cadastro. Há referências legadas salvas como string; as consultas do relatório aceitam as duas representações.

Os nomes são resolvidos a partir do estado atual, não de cópia histórica imutável. As cardinalidades expressam o relacionamento esperado; excluir uma referência sem exclusão em cascata pode deixar histórico órfão, tratado com indicação de indisponível.

## Requisitos não funcionais do relatório

| ID | Requisito verificável | Como verificar |
| --- | --- | --- |
| RNF-REL-01 | Valores com tags, aspas, acentos, ponto e vírgula, quebras de linha e sinais de fórmula devem permanecer conteúdo seguro na exportação. | Testes parametrizados de HTML/CSV, incluindo script, aspas e início de fórmula após espaços. |
| RNF-REL-02 | Compartilhar CSV somente depois da Promise de escrita concluir. Na rejeição, não acionar compartilhamento. | Teste com Promise controlada e teste com falha de escrita. |
| RNF-REL-03 | Na web, relatório deve permitir consulta e exportação sem rolagem horizontal em larguras 320, 360, 390, 768 e 1440 px. | Cenários Playwright e imagens do relatório nas cinco larguras, nomes extensos e ampliação de fonte. |
| RNF-REL-04 | PDF deve ter formato A4, logo legível e dados de vínculo/reunião sem sobreposição no conjunto de exemplo. | Geração pelo motor de impressão do navegador, pdfinfo e renderização das páginas para inspeção. Não substitui renderização/compartilhamento em Android e iOS. |

Não estabelecemos meta de tempo de resposta sem fixar volume de dados, rede e equipamento. O endpoint não tem paginação; grandes históricos precisam de medição específica antes de alegar desempenho em escala.

## Testes executados em 26/11/2026

| Grupo | Resultado e alcance |
| --- | --- |
| Frontend | npm ci --ignore-scripts, typecheck e lint concluídos; **47 testes aprovados**, sendo 33 específicos de serialização/exportação do relatório. Dependências nativas simuladas nesses testes. |
| Backend | Build e lint aprovados; **215 testes em 15 arquivos aprovados** na suíte existente. Não são 215 novos testes de relatório. |
| Integração relatório/HTTP/MongoDB | Runner específico aprovado com MongoDB 8.0.16 temporário e dados fictícios. Autenticação, isolamento, vínculos, filtros e cálculos exercitados por HTTP com schemas/modelos reais. |
| Interface web | **21 cenários aprovados**, com API simulada e navegador Edge. Inclui cinco larguras, download CSV, impressão PDF, falhas 500/rede/401, troca rápida de filtro, nomes extensos, tema escuro, teclado e fonte ampliada. Sem exceções JavaScript nesses cenários. |
| PDF | Documento próprio A4 gerado e inspecionado visualmente. Não é captura da tela do app. |
| Android/iOS físico | Pendente: impressão, compartilhamento, cancelamento e navegação durante exportação. Os testes de módulos nativos usam mocks e não comprovam comportamento do aparelho. |

A integração HTTP cobre: API key ausente/incorreta; JWT ausente/inválido/expirado; conta inexistente/inativa; ADMIN_SISTEMA; tentativa de escolher usuario_id; presenças pendentes/recusadas/de outro participante; reunião futura/cancelada; duração ausente/invertida/futura; limite inicial inclusivo e final exclusivo; data impossível/período invertido; organização aprovada com vínculo pendente/revogado; comissão inativa; referência legada; organização/comissão sem reunião; histórico após revogação; referência excluída; 12 consultas concorrentes alternando duas contas; origem automática da saída.

### Pendências encontradas e limites

- **Acessibilidade web:** ControleSegmentado usa accessibilityState.checked, mas a versão instalada de React Native Web não expõe aria-checked nesse caminho. O estado selecionado não é anunciado corretamente por essa propriedade. O componente é compartilhado e não foi modificado nesta revisão exclusiva do relatório.
- A ampliação de fonte pode truncar rótulos da navegação inferior compartilhada. O título e o conteúdo do relatório foram verificados separadamente; isso não equivale a auditoria completa de acessibilidade.
- O relatório não executa File.move. O utilitário compartilhado entregarPdf ainda contém essa operação para outros módulos; a correção do relatório não comprova correção de atas.
- Auditoria npm do frontend apontou 10 avisos (8 moderados, 1 alto, 1 crítico) na árvore recebida. Requer análise e atualização de dependências pela equipe; o aviso não demonstra exploração no app. Não foi aplicado npm audit fix --force ou migração global nesta revisão.
- Sem ensaio de carga de grande histórico, avaliação com usuários reais, leitor de tela ou homologação móvel física. Foram testes funcionais e inspeções de interface.

### Versões instaladas utilizadas

| Ambiente/biblioteca | Versão |
| --- | --- |
| Node / npm | 24.14.0 / 11.14.1 |
| Expo | 58.0.26 |
| React / React Native | 19.3.0 / 0.88.1 |
| TypeScript | 6.0.3 |
| expo-print / expo-file-system | 58.0.9 / 58.0.14 |
| expo-sharing / expo-asset | 58.0.23 / 58.0.21 |
| NestJS common / Mongoose | 12.0.1 / 9.9.5 |
| MongoDB de integração | 8.0.16, temporário e isolado |

O lockfile atualizado da equipe permitiu npm ci nesta revisão. Não usamos a falha de instalação da cópia anterior como descrição do estado atual. Estas versões são do ambiente de validação; o APK instalado anteriormente no aparelho não é atualizado por um commit.

## Referências ao código e reprodução

- [Serviço e consultas](https://github.com/Conecta-IFSP/BACKEND/blob/99b6b4f944cc0b281aa20897802f77e1b65b74e4/src/relatorios/relatorios.service.ts).
- [Controller](https://github.com/Conecta-IFSP/BACKEND/blob/99b6b4f944cc0b281aa20897802f77e1b65b74e4/src/relatorios/relatorios.controller.ts) e [DTO](https://github.com/Conecta-IFSP/BACKEND/blob/99b6b4f944cc0b281aa20897802f77e1b65b74e4/src/relatorios/relatorio-individual.dto.ts).
- [Tela](https://github.com/Conecta-IFSP/FRONTEND/blob/a53accea8d46f06c7936c5d80195be0b2e538e61/src/app/%28abas%29/relatorio.tsx), [tipos](https://github.com/Conecta-IFSP/FRONTEND/blob/a53accea8d46f06c7936c5d80195be0b2e538e61/src/types/relatorio-individual.ts), [HTML e CSV](https://github.com/Conecta-IFSP/FRONTEND/blob/a53accea8d46f06c7936c5d80195be0b2e538e61/src/utils/relatorio-individual.ts), [exportação](https://github.com/Conecta-IFSP/FRONTEND/blob/a53accea8d46f06c7936c5d80195be0b2e538e61/src/services/exportar-relatorio-individual.ts).
- [Testes HTTP/MongoDB](https://github.com/Conecta-IFSP/BACKEND/blob/99b6b4f944cc0b281aa20897802f77e1b65b74e4/test/relatorio-individual-mongo.mjs) e [instruções e testes do frontend](https://github.com/Conecta-IFSP/FRONTEND/blob/a53accea8d46f06c7936c5d80195be0b2e538e61/tests/RELATORIO.md).
