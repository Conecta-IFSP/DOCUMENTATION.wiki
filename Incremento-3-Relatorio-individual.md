# Incremento 3 — Relatório individual

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de relatório individual. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Usuário comum | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso REL, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-rel-1.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-REL-01 | Consultar relatório individual | Usuário comum | RF-REL-01 / SD-REL-01 |
| UC-REL-02 | Exportar relatório individual em PDF | Usuário comum | RF-REL-02 / SD-REL-02 |
| UC-REL-03 | Exportar relatório individual em CSV | Usuário comum | RF-REL-03 / SD-REL-03 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-REL-01 — Consultar relatório individual

| Campo | Especificação |
| --- | --- |
| Função | Consultar relatório individual |
| Descrição | usuario {nome, email}, gerada_em, periodo, resumo {reunioes, minutos_registrados, registros_sem_duracao} e reunioes {reuniao_id, titulo, comissao, organizacao, local, inicio, fim, dia_inteiro, entrada, saida, minutos}. Histórico individual exibido, inclusive após vínculo deixar de existir. |
| Entradas | de e ate opcionais ISO8601; usuário identificado exclusivamente por JWT. |
| Origem | Usuário comum. TelaRelatorioIndividual. |
| Saída | usuario {nome, email}, gerada_em, periodo, resumo {reunioes, minutos_registrados, registros_sem_duracao} e reunioes {reuniao_id, titulo, comissao, organizacao, local, inicio, fim, dia_inteiro, entrada, saida, minutos}. |
| Destino | TelaRelatorioIndividual; persistência somente quando descrita na Ação. |
| Ação | **GET /relatorios/individual** → RelatoriosController.individual() → RelatoriosService.individual(). RelatoriosService.individual() valida de<ate, busca usuario ativo pelo sub e consulta reunioes AGENDADA com inicio<=gerada_em, inicio>=de e inicio<ate quando informados. $elemMatch exige no mesmo participante o próprio ID (ObjectId ou string legada), presenca.CONFIRMADA e entrada<=gerada_em. Popula nome da comissão/organização, ordena inicio e _id decrescentes e extrai apenas a própria presença. Calcula minutos=floor((saida-entrada)/60000) apenas se saida válida,>=entrada e<=gerada_em; nos demais casos minutos=null. Soma só durações válidas. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Histórico individual exibido, inclusive após vínculo deixar de existir. |
| Efeitos colaterais | Nenhuma coleção de relatórios é criada; nomes ausentes usam Comissão/Organização indisponível. |

#### SD-REL-01

[Implementação de RelatoriosService.individual()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/relatorios/relatorios.service.ts#L17).

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as RelatoriosController
    participant S as RelatoriosService
    participant D0 as Model<UsuarioDocument> (usuarios)
    participant D1 as Model<ReuniaoDocument> (reunioes)
    Note over U,T: Consultar relatório individual
    T->>T: api("/relatorios/individual", "GET", corpo)
    Note over T,C: HTTP GET /relatorios/individual, autenticação e DTO antes do controller
    T->>C: individual(req, filtros)
    C->>S: individual(req.usuario.sub, filtros)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findById(usuarioId)
    D0-->>S: retorno da operação
    S->>D1: find(argumento1)
    D1-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

<details>
<summary>Argumentos utilizados nesta sequência</summary>

Os nomes abaixo abreviam expressões literais do método para manter o diagrama legível. Não são parâmetros adicionais da API. Encadeamentos de consulta como select(), populate(), sort(), lean() e exec() permanecem no método vinculado; filtros e ordenação estão descritos na Ação.

```typescript
const argumento1 = {
      situacao: SituacaoReuniao.AGENDADA,
      inicio: { $lte: geradaEm, ...(de ? { $gte: de } : {}), ...(ate ? { $lt: ate } : {}) },
      participantes: { $elemMatch: {
        // Compatibilidade com referências antigas salvas como string no schema existente.
        usuario_id: { $in: [new Types.ObjectId(usuarioId), usuarioId] },
        'presenca.situacao': SituacaoPresenca.CONFIRMADA,
        'presenca.entrada': { $lte: geradaEm },
      } },
    };
```

</details>

### RF-REL-02 — Exportar relatório individual em PDF

| Campo | Especificação |
| --- | --- |
| Função | Exportar relatório individual em PDF |
| Descrição | PDF com dados do relatório consultado. Arquivo disponível para salvar/compartilhar. |
| Entradas | RelatorioIndividual já carregado e formato pdf. |
| Origem | Usuário comum. TelaRelatorioIndividual. |
| Saída | PDF com dados do relatório consultado. |
| Destino | TelaRelatorioIndividual; persistência somente quando descrita na Ação. |
| Ação | exportarRelatorioIndividual() carrega logo-titulo.png por Asset e converte em data URI. htmlRelatorioIndividual() escapa campos e monta documento A4 com logo, título Relatório Individual, identificação, período, resumo e reuniões. No Android/iOS gera PDF por Print.printToFileAsync({html, width:595, height:842}), move para cache e compartilha. Na web abre janela durante o clique, escreve HTML, aguarda imagens/fontes e chama print(); não imprime a tela da aplicação. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Arquivo disponível para salvar/compartilhar. |
| Efeitos colaterais | Cache temporário no dispositivo; janela de impressão na web. |

#### SD-REL-02

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as TelaRelatorioIndividual
    participant S as exportarRelatorioIndividual
    Note over U,T: Exportar relatório individual em PDF
    T->>S: exportarRelatorioIndividual(relatorio, "pdf")
    Note over T,S: Print.printToFileAsync no nativo, janela.print() na web
    S-->>T: resultado ou erro
    Note over T: Arquivo disponível para salvar/compartilhar.
```

### RF-REL-03 — Exportar relatório individual em CSV

| Campo | Especificação |
| --- | --- |
| Função | Exportar relatório individual em CSV |
| Descrição | CSV com as reuniões do período selecionado. Arquivo exportado sem nova consulta ao banco. |
| Entradas | RelatorioIndividual já carregado e formato csv. |
| Origem | Usuário comum. TelaRelatorioIndividual. |
| Saída | CSV com as reuniões do período selecionado. |
| Destino | TelaRelatorioIndividual; persistência somente quando descrita na Ação. |
| Ação | csvRelatorioIndividual() monta cabeçalho e uma linha por reunião, usa BOM UTF-8, separador ponto-e-vírgula, aspas/escape e datas ISO em UTC. Neutraliza células que poderiam ser interpretadas como fórmula. Na web gera Blob e download relatorio-individual.csv; no dispositivo grava File(Paths.cache,...) e usa Sharing.shareAsync com text/csv. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Arquivo exportado sem nova consulta ao banco. |
| Efeitos colaterais | Não inventa saída nem duração de registro incompleto. |

#### SD-REL-03

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as TelaRelatorioIndividual
    participant S as exportarRelatorioIndividual
    Note over U,T: Exportar relatório individual em CSV
    T->>S: exportarRelatorioIndividual(relatorio, "csv")
    Note over T,S: csvRelatorioIndividual() monta texto, File/Sharing ou Blob/download
    S-->>T: resultado ou erro
    Note over T: Arquivo exportado sem nova consulta ao banco.
```

## Classes e componentes

O diagrama apresenta dependências de uso (seta tracejada). A composição dos subdocumentos e suas cardinalidades estão no modelo de dados. Telas React são componentes funcionais, não classes de domínio. As linhas de vida das sequências identificam componentes, módulos e instâncias das classes reais. A comunicação HTTP aparece como nota; a mensagem dirigida ao controller usa seu método TypeScript.

```mermaid
classDiagram
    class RelatoriosController {
        +individual()
    }
    class RelatoriosService {
        +individual()
    }
    class Reuniao {
        +number presencas_revisao
        +__hash__string__inicio__Date__fim__Date__responsavel_id__string__criado_em__Date__ acesso_presenca
        +Record_string__unknown_[] historico_presencas
        +Ata ata
        +Votacao[] votacoes
        +Ata[] atas_canceladas
        +ObjectId comissao_id
        +string titulo
        +string local
        +Date inicio
        +Date fim
        +boolean dia_inteiro
        +Date horario_alterado_em
        +Anexo[] anexos
        +string pauta
        +ObjectId criada_por
    }
    RelatoriosController ..> RelatoriosService : delega
    RelatoriosService ..> Reuniao : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [RelatoriosController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/relatorios/relatorios.controller.ts#L7) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [RelatoriosService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/relatorios/relatorios.service.ts#L10) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `individual()` |

[Reuniao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L226): Agendamento e agregado de participantes, anexos, presenças, atas e votações. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Reuniao](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `GET /relatorios/individual` | [RelatoriosController.individual()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/relatorios/relatorios.controller.ts#L12) → RelatoriosService.individual() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |

### RelatorioIndividualDto

[RelatorioIndividualDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/relatorios/relatorio-individual.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| de | string | @IsOptional(); @IsISO8601({ strict: true }, { message: 'Informe uma data inicial válida' }) |
| ate | string | @IsOptional(); @IsISO8601({ strict: true }, { message: 'Informe uma data final válida' }) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
