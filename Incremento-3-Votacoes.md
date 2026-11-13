# Incremento 3 — Votações

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de votações. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Responsável da comissão | Papel RESPONSAVEL na equipe; chamado presidente nas telas. Não é automaticamente administrador da organização. |
| Participante da reunião | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso VOT, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-vot-1.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-VOT-01 | Abrir votação | Responsável da comissão | RF-VOT-01 / SD-VOT-01 |
| UC-VOT-02 | Registrar voto | Participante da reunião | RF-VOT-02 / SD-VOT-02 |
| UC-VOT-03 | Encerrar votação | Responsável da comissão | RF-VOT-03 / SD-VOT-03 |
| UC-VOT-04 | Consultar andamento e resultado de votação | Participante da reunião | RF-VOT-04 / SD-VOT-04 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-VOT-01 — Abrir votação

| Campo | Especificação |
| --- | --- |
| Função | Abrir votação |
| Descrição | reunião com votação aberta, total_votos=0, meu_voto=null, resultado=null. Votação disponível aos participantes. |
| Entradas | id, titulo 3–200, descricao opcional até 1000, opcoes com2–10 textos de 1–80 caracteres. |
| Origem | Responsável da comissão. TelaReuniao / VotacoesReuniao. |
| Saída | reunião com votação aberta, total_votos=0, meu_voto=null, resultado=null. |
| Destino | TelaReuniao / VotacoesReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/votacoes** → ReunioesController.abrirVotacao() → ReunioesService.abrirVotacao(). carregar() exige participante. exigirPresidente() exige RESPONSAVEL da comissão ativa. Exige AGENDADA e inicio<=agora<fim. Recusa opções duplicadas após trim e comparação em minúsculas. findOneAndUpdate filtra _id, AGENDADA, fim>agora e faz $push em votacoes com novo ObjectId, ABERTA, aberta_por, aberta_em e votos=[]. VotacoesReuniao oferece inicialmente Sim, Não, Abstenção, editáveis. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Votação disponível aos participantes. |
| Efeitos colaterais | Permite várias votações abertas na mesma reunião. |

#### SD-VOT-01

[Implementação de ReunioesService.abrirVotacao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L966). Operações auxiliares chamadas pelo método: `carregar()`, `exigirPresidente()`, `exigirAgendada()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Abrir votação
    T->>T: api("/reunioes/:id/votacoes", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/votacoes, autenticação e DTO antes do controller
    T->>C: abrirVotacao(id, dto, req)
    C->>S: abrirVotacao(id, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: exigirPresidente(reuniao, usuarioId)
    S->>S: exigirAgendada(reuniao)
    S->>D0: findOneAndUpdate(argumento1, argumento2, { returnDocument: 'after', runValidators: true })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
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
          _id: id,
          situacao: SituacaoReuniao.AGENDADA,
          fim: { $gt: agora },
        };

const argumento2 = {
          $push: {
            votacoes: {
              _id: new Types.ObjectId(),
              titulo: dto.titulo,
              descricao: dto.descricao ?? '',
              opcoes: dto.opcoes,
              situacao: SituacaoVotacao.ABERTA,
              aberta_por: new Types.ObjectId(usuarioId),
              aberta_em: agora,
              votos: [],
            },
          },
        };
```

</details>

### RF-VOT-02 — Registrar voto

| Campo | Especificação |
| --- | --- |
| Função | Registrar voto |
| Descrição | reunião com total_votos e meu_voto atualizados. Um voto por usuário na votação. |
| Entradas | id, votacaoId, opcao inteira >=0 e menor que opcoes.length. |
| Origem | Participante da reunião. TelaReuniao / VotacoesReuniao. |
| Saída | reunião com total_votos e meu_voto atualizados. |
| Destino | TelaReuniao / VotacoesReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/votacoes/:votacaoId/votos** → ReunioesController.votar() → ReunioesService.votar(). Exige reunião não cancelada, votação ABERTA e fim futuro. Precisa existir entrada AGUARDANDO ou CONFIRMADA e nenhuma saída; RECUSADA não vota. Recusa voto anterior do usuário (409). findOneAndUpdate repete estados em $elemMatch de votacoes e participantes, impede usuario_id repetido e usa $push em votacoes.$[votacao].votos com arrayFilters pelo id. Grava usuario_id, opcao, votado_em. O app pede confirmação e não oferece troca de voto. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Um voto por usuário na votação. |
| Efeitos colaterais | O voto é identificado no banco; a resposta não expõe votos individuais de terceiros. |

#### SD-VOT-02

[Implementação de ReunioesService.votar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L1009). Operações auxiliares chamadas pelo método: `carregar()`, `exigirAgendada()`, `buscarVotacao()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Registrar voto
    T->>T: api("/reunioes/:id/votacoes/:votacaoId/votos", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/votacoes/:votacaoId/votos, autenticação e DTO antes do controller
    T->>C: votar(id, votacaoId, dto, req)
    C->>S: votar(id, votacaoId, dto.opcao, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: exigirAgendada(reuniao)
    S->>S: buscarVotacao(reuniao, votacaoId)
    S->>D0: findOneAndUpdate(argumento1, argumento2, argumento3)
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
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
          _id: id,
          situacao: SituacaoReuniao.AGENDADA,
          fim: { $gt: agora },
          votacoes: {
            $elemMatch: {
              _id: new Types.ObjectId(votacaoId),
              situacao: SituacaoVotacao.ABERTA,
              'votos.usuario_id': { $ne: usuario },
            },
          },
          participantes: {
            $elemMatch: {
              usuario_id: usuario,
              'presenca.situacao': {
                $in: [SituacaoPresenca.AGUARDANDO, SituacaoPresenca.CONFIRMADA],
              },
              'presenca.saida': { $exists: false },
            },
          },
        };

const argumento2 = {
          $push: {
            'votacoes.$[votacao].votos': {
              usuario_id: usuario,
              opcao,
              votado_em: agora,
            },
          },
        };

const argumento3 = {
          arrayFilters: [{ 'votacao._id': new Types.ObjectId(votacaoId) }],
          returnDocument: 'after',
          runValidators: true,
        };
```

</details>

### RF-VOT-03 — Encerrar votação

| Campo | Especificação |
| --- | --- |
| Função | Encerrar votação |
| Descrição | votação encerrada com resultado. Novos votos recusados. |
| Entradas | id e votacaoId; confirmação na tela. |
| Origem | Responsável da comissão. TelaReuniao / VotacoesReuniao. |
| Saída | votação encerrada com resultado. |
| Destino | TelaReuniao / VotacoesReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/votacoes/:votacaoId/encerrar** → ReunioesController.encerrarVotacao() → ReunioesService.encerrarVotacao(). Exige participação, responsabilidade atual da comissão ativa, reunião não cancelada e votação ABERTA. findOneAndUpdate filtra votação pelo _id e estado anterior; grava situacao=ENCERRADA e encerrada_em=min(agora, fim). apresentarVotacao() passa a devolver contagens por opção. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Novos votos recusados. |
| Efeitos colaterais | Sem reabertura ou edição de votos. |

#### SD-VOT-03

[Implementação de ReunioesService.encerrarVotacao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L1079). Operações auxiliares chamadas pelo método: `carregar()`, `exigirPresidente()`, `exigirAgendada()`, `buscarVotacao()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Encerrar votação
    T->>T: api("/reunioes/:id/votacoes/:votacaoId/encerrar", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/votacoes/:votacaoId/encerrar, autenticação e DTO antes do controller
    T->>C: encerrarVotacao(id, votacaoId, req)
    C->>S: encerrarVotacao(id, votacaoId, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: exigirPresidente(reuniao, usuarioId)
    S->>S: exigirAgendada(reuniao)
    S->>S: buscarVotacao(reuniao, votacaoId)
    S->>D0: findOneAndUpdate(argumento1, argumento2, { returnDocument: 'after', runValidators: true })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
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
          _id: id,
          situacao: SituacaoReuniao.AGENDADA,
          votacoes: {
            $elemMatch: {
              _id: new Types.ObjectId(votacaoId),
              situacao: SituacaoVotacao.ABERTA,
            },
          },
        };

const argumento2 = {
          $set: {
            'votacoes.$.situacao': SituacaoVotacao.ENCERRADA,
            'votacoes.$.encerrada_em': agora > reuniao.fim ? reuniao.fim : agora,
          },
        };
```

</details>

### RF-VOT-04 — Consultar andamento e resultado de votação

| Campo | Especificação |
| --- | --- |
| Função | Consultar andamento e resultado de votação |
| Descrição | estado da votação, voto próprio e resultado agregado quando encerrada. Resultado consultado; votos de terceiros não são enviados. |
| Entradas | id, consulta GET /reunioes/:id. |
| Origem | Participante da reunião. TelaReuniao / VotacoesReuniao. |
| Saída | estado da votação, voto próprio e resultado agregado quando encerrada. |
| Destino | TelaReuniao / VotacoesReuniao; persistência somente quando descrita na Ação. |
| Ação | apresentarVotacao(votacao, fim, usuarioId) retorna _id, titulo, descricao, opcoes, situacao, aberta_em, encerrada_em, total_votos, meu_voto e resultado. Antes de encerrar, resultado=null. Depois, conta votos de cada índice. Quando fim<=agora, apresenta ABERTA como ENCERRADA com encerrada_em=fim, sem gravar essa transição no banco. VotacoesReuniao mostra contagem, percentual e opção do próprio usuário. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Resultado consultado; votos de terceiros não são enviados. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-VOT-04

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante
    participant T as TelaReuniao
    participant A as api
    participant C as ReunioesController
    participant S as ReunioesService
    participant V as VotacoesReuniao
    Note over U,T: Consultar votações da reunião
    T->>A: api("/reunioes/" + id)
    A->>C: buscarPorId(id, req)
    C->>S: buscarPorId(id, req.usuario.sub)
    S->>S: apresentar(reuniao, usuarioId)
    S->>S: apresentarVotacao(votacao, fim, usuarioId)
    S-->>C: reuniao com total_votos, meu_voto e resultado
    C-->>A: JSON autorizado
    A-->>T: Resultado
    Note over T,V: Renderiza os dados, resultado nulo enquanto aberta
```

## Classes e componentes

O diagrama apresenta dependências de uso (seta tracejada). A composição dos subdocumentos e suas cardinalidades estão no modelo de dados. Telas React são componentes funcionais, não classes de domínio. As linhas de vida das sequências identificam componentes, módulos e instâncias das classes reais. A comunicação HTTP aparece como nota; a mensagem dirigida ao controller usa seu método TypeScript.

```mermaid
classDiagram
    class ReunioesController {
        +abrirVotacao()
        +votar()
        +encerrarVotacao()
    }
    class ReunioesService {
        +abrirVotacao()
        +votar()
        +encerrarVotacao()
    }
    class Votacao {
        +ObjectId _id
        +string titulo
        +string descricao
        +string[] opcoes
        +SituacaoVotacao situacao
        +ObjectId aberta_por
        +Date aberta_em
        +Date encerrada_em
        +Voto[] votos
    }
    ReunioesController ..> ReunioesService : delega
    ReunioesService ..> Votacao : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [ReunioesController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L43) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [ReunioesService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L71) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `abrirVotacao()`, `votar()`, `encerrarVotacao()` |

[Votacao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L172): Questão deliberativa com opções e votos embutidos na reunião. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Votacao](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `POST /reunioes/:id/votacoes` | [ReunioesController.abrirVotacao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L206) → ReunioesService.abrirVotacao() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/votacoes/:votacaoId/votos` | [ReunioesController.votar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L215) → ReunioesService.votar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/votacoes/:votacaoId/encerrar` | [ReunioesController.encerrarVotacao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L230) → ReunioesService.encerrarVotacao() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |

### AbrirVotacaoDto

[AbrirVotacaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/votacao.dto.ts#L17) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| titulo | string | @Transform(aparar); @IsString({ message: 'Informe o assunto da votação' }); @MinLength(3, { message: 'Informe um assunto com pelo menos 3 caracteres' }); @MaxLength(200, { message: 'O assunto deve ter até 200 caracteres' }) |
| descricao | string | @IsOptional(); @Transform(aparar); @IsString({ message: 'A descrição deve ser um texto' }); @MaxLength(1000, { message: 'A descrição deve ter até 1000 caracteres' }) |
| opcoes | string[] | @Transform(({ value }: { value: unknown }) => Array.isArray(value) ? value.map((item) => (typeof item === 'string' ? item.trim() : item)) : value, ); @IsArray({ message: 'Informe as opções de voto' }); @ArrayMinSize(2, { message: 'Informe pelo menos 2 opções de voto' }); @ArrayMaxSize(10, { message: 'Informe no máximo 10 opções de voto' }); @IsString({ each: true, message: 'Cada opção deve ser um texto' }); @MinLength(1, { each: true, message: 'Preencha todas as opções de voto' }); @MaxLength(80, { each: true, message: 'Cada opção deve ter até 80 caracteres' }) |

### VotarDto

[VotarDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/votacao.dto.ts#L44) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| opcao | number | @IsInt({ message: 'Escolha uma opção de voto' }); @Min(0, { message: 'Escolha uma opção de voto' }) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
