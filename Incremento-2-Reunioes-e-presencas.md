# Incremento 2 — Reuniões, convites e presenças

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de reuniões, convites e presenças. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Participante da reunião | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Responsável da comissão | Papel RESPONSAVEL na equipe; chamado presidente nas telas. Não é automaticamente administrador da organização. |
| Criador da reunião | Usuário identificado em criada_por; algumas rotas preservam essa autorização mesmo quando a responsabilidade da comissão muda. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso REU, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-reu-1.svg)

![Casos de uso REU, parte 2](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-reu-2.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-REU-01 | Consultar agenda | Participante da reunião | RF-REU-01 / SD-REU-01 |
| UC-REU-02 | Consultar detalhes da reunião | Participante da reunião | RF-REU-02 / SD-REU-02 |
| UC-REU-03 | Agendar reunião | Responsável da comissão | RF-REU-03 / SD-REU-03 |
| UC-REU-04 | Editar ou cancelar reunião | Criador da reunião | RF-REU-04 / SD-REU-04 |
| UC-REU-05 | Aceitar ou recusar convite de reunião | Participante da reunião | RF-REU-05 / SD-REU-05 |
| UC-REU-06 | Informar entrada pela reunião | Participante da reunião | RF-REU-06 / SD-REU-06 |
| UC-REU-07 | Informar saída pela reunião | Participante da reunião | RF-REU-07 / SD-REU-07 |
| UC-REU-08 | Confirmar ou recusar presença | Criador da reunião | RF-REU-08 / SD-REU-08 |
| UC-REU-09 | Consultar e compartilhar lista de presença | Participante da reunião | RF-REU-09 / SD-REU-09 |
| UC-REU-10 | Anexar arquivo à reunião | Criador da reunião | RF-REU-10 / SD-REU-10 |
| UC-REU-11 | Baixar anexo | Participante da reunião | RF-REU-11 / SD-REU-11 |
| UC-REU-12 | Remover anexo | Criador da reunião | RF-REU-12 / SD-REU-12 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-REU-01 — Consultar agenda

| Campo | Especificação |
| --- | --- |
| Função | Consultar agenda |
| Descrição | reuniões autorizadas, com sou_dono e votações apresentadas sem votos individuais de terceiros. Agenda exibida sem alteração. |
| Entradas | de, ate e comissao_id opcionais na query. |
| Origem | Participante da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reuniões autorizadas, com sou_dono e votações apresentadas sem votos individuais de terceiros. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **GET /reunioes** → ReunioesController.listar() → ReunioesService.listar(). Busca reunioes com participantes.usuario_id igual ao ObjectId do solicitante. de aplica fim >= de; ate aplica inicio <= ate, selecionando interseção de períodos. comissao_id usa igualdade de ObjectId. Popula comissao_id (nome, organizacao_id) e participantes.usuario_id (nome, email), ordena inicio crescente e apresentar() remove acesso_presenca/historico_presencas e sanitiza votos. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Agenda exibida sem alteração. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-REU-01

[Implementação de ReunioesService.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L284). Operações auxiliares chamadas pelo método: `validarUsuario()`, `lerData()`, `validarId()`, `apresentar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Consultar agenda
    T->>T: api("/reunioes", "GET", corpo)
    Note over T,C: HTTP GET /reunioes, autenticação e DTO antes do controller
    T->>C: listar(req, de, ate, comissaoId)
    C->>S: listar(req.usuario.sub, { de, ate, comissao_id: comissaoId, })
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarUsuario(usuarioId)
    S->>D0: find(consulta)
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-REU-02 — Consultar detalhes da reunião

| Campo | Especificação |
| --- | --- |
| Função | Consultar detalhes da reunião |
| Descrição | reunião, equipe, pauta, anexos, ata e votações permitidas. Detalhes exibidos. |
| Entradas | id da reunião. |
| Origem | Participante da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião, equipe, pauta, anexos, ata e votações permitidas. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **GET /reunioes/:id** → ReunioesController.buscarPorId() → ReunioesService.buscarPorId(). carregar() valida id, usuário ativo e existência, exigindo o próprio usuario_id em participantes. popular() carrega comissão e nomes/e-mails dos participantes; apresentar() devolve dados públicos, sou_dono e contagem de votações. A consulta não registra entrada nem aceita convite. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Detalhes exibidos. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-REU-02

[Implementação de ReunioesService.buscarPorId()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L306). Operações auxiliares chamadas pelo método: `carregar()`, `apresentar()`, `popular()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService

    Note over U,T: Consultar detalhes da reunião
    T->>T: api("/reunioes/:id", "GET", corpo)
    Note over T,C: HTTP GET /reunioes/:id, autenticação e DTO antes do controller
    T->>C: buscarPorId(id, req)
    C->>S: buscarPorId(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-REU-03 — Agendar reunião

| Campo | Especificação |
| --- | --- |
| Função | Agendar reunião |
| Descrição | reunião criada, participantes e comissão populados. Reunião AGENDADA com convites. |
| Entradas | CreateReuniaoDto: comissao_id, titulo, inicio, fim, local?, pauta?, dia_inteiro?, convidados_ids?. |
| Origem | Responsável da comissão. TelaReuniao / FormularioReuniao. |
| Saída | reunião criada, participantes e comissão populados. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes** → ReunioesController.criar() → ReunioesService.criar(). autorizarResponsavel() exige RESPONSAVEL na comissão ativa e vínculo aprovado na organização aprovada. Converte início/fim para Date e exige fim>inicio e fim>agora. convidados_ids só pode conter membros da comissão; lista vazia mantém apenas o organizador, campo ausente usa todos por compatibilidade. Deduplica IDs com Set, inclui organizador com ACEITO e demais com PENDENTE. create() grava em reunioes; dia_inteiro é booleano e os instantes do dia são calculados no formulário. A API não transforma sozinha datas arbitrárias em dia inteiro. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Reunião AGENDADA com convites. |
| Efeitos colaterais | Anexos são enviados depois, por requisições separadas. |

#### SD-REU-03

[Implementação de ReunioesService.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L242). Operações auxiliares chamadas pelo método: `autorizarResponsavel()`, `lerData()`, `validarHorario()`, `apresentar()`, `popular()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Agendar reunião
    T->>T: api("/reunioes", "POST", corpo)
    Note over T,C: HTTP POST /reunioes, autenticação e DTO antes do controller
    T->>C: criar(dto, req)
    C->>S: criar(dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: autorizarResponsavel(dto.comissao_id, usuarioId)
    S->>S: lerData(dto.inicio, 'Informe um início válido')
    S->>S: lerData(dto.fim, 'Informe um término válido')
    S->>S: validarHorario(inicio, fim)
    S->>D0: create(argumento1)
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
      comissao_id: comissao._id,
      titulo: dto.titulo,
      local: dto.local ?? '',
      inicio,
      fim,
      dia_inteiro: dto.dia_inteiro ?? false,
      pauta: dto.pauta ?? '',
      criada_por: new Types.ObjectId(usuarioId),
      situacao: SituacaoReuniao.AGENDADA,
      participantes: participantesIds.map((id) => ({
        usuario_id: new Types.ObjectId(id),
        convite:
          id === usuarioId ? RespostaConvite.ACEITO : RespostaConvite.PENDENTE,
      })),
    };
```

</details>

### RF-REU-04 — Editar ou cancelar reunião

| Campo | Especificação |
| --- | --- |
| Função | Editar ou cancelar reunião |
| Descrição | reunião atualizada. Novos dados ou cancelamento persistidos. |
| Entradas | id e UpdateReuniaoDto; cancelamento usa apenas situacao=CANCELADA. |
| Origem | Criador da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião atualizada. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /reunioes/:id** → ReunioesController.atualizar() → ReunioesService.atualizar(). atualizar() recusa misturar cancelamento com edição. carregarComoDono() exige criada_por=sub. editar() exige reunião não cancelada e ainda não terminada; mudança de horário é recusada após inicio. Ao mudar datas/dia_inteiro, participantes exceto criador voltam a PENDENTE e horario_alterado_em recebe agora. Alterar convidados também exige responsabilidade atual e pertença à comissão; mantém apenas IDs desejados e inclui novos pendentes. findOneAndUpdate compara atualizado_em lido, status e fim futuro. cancelar() grava somente situacao=CANCELADA, com filtro de criada_por/status/fim. Conflito retorna 409. |
| Pré-condição | Conta ativa, JWT válido e O identificador da conta corresponde a criada_por da reunião. |
| Pós-condição | Novos dados ou cancelamento persistidos. |
| Efeitos colaterais | Mudança de horário invalida links antigos pela comparação das datas; convites precisam ser reconfirmados. |

#### SD-REU-04

[Implementação de ReunioesService.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L311). Operações auxiliares chamadas pelo método: `cancelar()`, `editar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Criador da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    Note over U,T: Editar ou cancelar reunião
    T->>T: api("/reunioes/:id", "PATCH", corpo)
    Note over T,C: HTTP PATCH /reunioes/:id, autenticação e DTO antes do controller
    T->>C: atualizar(id, dto, req)
    C->>S: atualizar(id, dto, req.usuario.sub)
    Note over S: Regras, filtros e gravações detalhados no campo Ação de RF-REU-04
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-REU-05 — Aceitar ou recusar convite de reunião

| Campo | Especificação |
| --- | --- |
| Função | Aceitar ou recusar convite de reunião |
| Descrição | reunião atualizada. Resposta do próprio convidado persistida. |
| Entradas | id e aceito booleano. |
| Origem | Participante da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião atualizada. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /reunioes/:id/convite** → ReunioesController.responderConvite() → ReunioesService.responderConvite(). carregar() exige participação; criador não responde ao próprio convite. Exige reunião AGENDADA ainda não terminada. Recusar depois de ter aceitado é permitido apenas sem presenca. findOneAndUpdate usa $elemMatch com próprio usuario_id e, para recusa, ausência de presenca; $set participantes.$.convite recebe ACEITO ou RECUSADO. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Resposta do próprio convidado persistida. |
| Efeitos colaterais | Não registra presença. |

#### SD-REU-05

[Implementação de ReunioesService.responderConvite()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L449). Operações auxiliares chamadas pelo método: `carregar()`, `exigirAgendada()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Aceitar ou recusar convite de reunião
    T->>T: api("/reunioes/:id/convite", "PATCH", corpo)
    Note over T,C: HTTP PATCH /reunioes/:id/convite, autenticação e DTO antes do controller
    T->>C: responderConvite(id, dto, req)
    C->>S: responderConvite(id, dto.aceito, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: exigirAgendada(reuniao)
    S->>D0: findOneAndUpdate(argumento1, argumento2, { returnDocument: 'after', runValidators: true })
    D0-->>S: retorno da operação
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
          _id: id,
          situacao: SituacaoReuniao.AGENDADA,
          participantes: {
            $elemMatch: {
              usuario_id: new Types.ObjectId(usuarioId),
              ...(aceito ? {} : { presenca: { $exists: false } }),
            },
          },
        };

const argumento2 = {
          $set: {
            'participantes.$.convite': aceito
              ? RespostaConvite.ACEITO
              : RespostaConvite.RECUSADO,
          },
        };
```

</details>

### RF-REU-06 — Informar entrada pela reunião

| Campo | Especificação |
| --- | --- |
| Função | Informar entrada pela reunião |
| Descrição | reunião com entrada. Presença criada uma vez. |
| Entradas | id; horário obtido do servidor. |
| Origem | Participante da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião com entrada. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/entrada** → ReunioesController.marcarEntrada() → ReunioesService.marcarEntrada(). Exige reunião não cancelada, ata ausente/RASCUNHO e agora entre inicio e fim. Convite RECUSADO e presença existente são recusados; PENDENTE não é bloqueado por esta rota. findOneAndUpdate filtra participante sem presenca, grava entrada=agora, marcada_por=PROPRIO e situacao CONFIRMADA para criador ou AGUARDANDO para demais. Incrementa presencas_revisao. Esta rota difere da entrada por link, que exige ACEITO e confirma imediatamente. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Presença criada uma vez. |
| Efeitos colaterais | Demais participantes dependem de confirmação no fluxo tradicional. |

#### SD-REU-06

[Implementação de ReunioesService.marcarEntrada()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L489). Operações auxiliares chamadas pelo método: `carregar()`, `exigirAgendada()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Informar entrada pela reunião
    T->>T: api("/reunioes/:id/entrada", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/entrada, autenticação e DTO antes do controller
    T->>C: marcarEntrada(id, req)
    C->>S: marcarEntrada(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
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
          ata: reuniao.ata ?? { $exists: false },
          situacao: SituacaoReuniao.AGENDADA,
          participantes: {
            $elemMatch: {
              usuario_id: new Types.ObjectId(usuarioId),
              convite: { $ne: RespostaConvite.RECUSADO },
              presenca: { $exists: false },
            },
          },
        };

const argumento2 = {
          $inc: { presencas_revisao: 1 },
          $set: {
            'participantes.$.presenca': {
              entrada: agora,
              situacao: dono
                ? SituacaoPresenca.CONFIRMADA
                : SituacaoPresenca.AGUARDANDO,
              marcada_por: OrigemPresenca.PROPRIO,
            },
          },
        };
```

</details>

### RF-REU-07 — Informar saída pela reunião

| Campo | Especificação |
| --- | --- |
| Função | Informar saída pela reunião |
| Descrição | reunião com saída. Intervalo de participação encerrado. |
| Entradas | id; horário obtido do servidor. |
| Origem | Participante da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião com saída. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/saida** → ReunioesController.marcarSaida() → ReunioesService.marcarSaida(). Exige reunião não cancelada e ata ausente/RASCUNHO. Precisa existir presenca não RECUSADA e sem saida. Grava participantes.$.presenca.saida como o menor valor entre agora e fim, com filtro de participante e ausência de saída; incrementa presencas_revisao. Saída repetida retorna 409. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Intervalo de participação encerrado. |
| Efeitos colaterais | Pode registrar depois do término, limitado ao fim agendado. |

#### SD-REU-07

[Implementação de ReunioesService.marcarSaida()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L540). Operações auxiliares chamadas pelo método: `carregar()`, `exigirAgendada()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Informar saída pela reunião
    T->>T: api("/reunioes/:id/saida", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/saida, autenticação e DTO antes do controller
    T->>C: marcarSaida(id, req)
    C->>S: marcarSaida(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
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
          ata: reuniao.ata ?? { $exists: false },
          participantes: {
            $elemMatch: {
              usuario_id: new Types.ObjectId(usuarioId),
              'presenca.saida': { $exists: false },
              'presenca.situacao': { $ne: SituacaoPresenca.RECUSADA },
            },
          },
        };

const argumento2 = {
          $inc: { presencas_revisao: 1 },
          $set: {
            'participantes.$.presenca.saida':
              agora > reuniao.fim ? reuniao.fim : agora,
          },
        };
```

</details>

### RF-REU-08 — Confirmar ou recusar presença

| Campo | Especificação |
| --- | --- |
| Função | Confirmar ou recusar presença |
| Descrição | reunião atualizada. Presença confirmada ou recusada. |
| Entradas | id, usuarioId, situacao CONFIRMADA ou RECUSADA. |
| Origem | Criador da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião atualizada. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /reunioes/:id/presencas/:usuarioId** → ReunioesController.atualizarPresenca() → ReunioesService.atualizarPresenca(). carregarComoDono() exige criador, reunião não cancelada, inicio já alcançado e ata ausente/RASCUNHO. Confere alvo participante. Sem entrada, recusar é inválido; confirmar cria entrada=inicio, marcada_por=RESPONSAVEL, situacao=CONFIRMADA. Com entrada existente, altera somente situacao. A atualização filtra o estado de existência anterior da presença e incrementa presencas_revisao. |
| Pré-condição | Conta ativa, JWT válido e O identificador da conta corresponde a criada_por da reunião. |
| Pós-condição | Presença confirmada ou recusada. |
| Efeitos colaterais | Esta rota não altera horários; a correção auditada está no Incremento 3. |

#### SD-REU-08

[Implementação de ReunioesService.atualizarPresenca()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L576). Operações auxiliares chamadas pelo método: `validarId()`, `carregarComoDono()`, `exigirAgendada()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Criador da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Confirmar ou recusar presença
    T->>T: api("/reunioes/:id/presencas/:usuarioId", "PATCH", corpo)
    Note over T,C: HTTP PATCH /reunioes/:id/presencas/:usuarioId, autenticação e DTO antes do controller
    T->>C: atualizarPresenca(id, usuarioId, dto, req)
    C->>S: atualizarPresenca(id, usuarioId, dto.situacao, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(participanteId)
    S->>S: carregarComoDono(id, usuarioId)
    S->>S: exigirAgendada(reuniao)
    S->>D0: findOneAndUpdate(argumento1, argumento2, { returnDocument: 'after', runValidators: true })
    D0-->>S: retorno da operação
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
          _id: id,
          ata: reuniao.ata ?? { $exists: false },
          situacao: SituacaoReuniao.AGENDADA,
          participantes: {
            $elemMatch: {
              usuario_id: usuarioAlvo,
              presenca: { $exists: Boolean(alvo.presenca) },
            },
          },
        };

const argumento2 = alvo.presenca
          ? { $set: { 'participantes.$.presenca.situacao': situacao }, $inc: { presencas_revisao: 1 } }
          : {
              $inc: { presencas_revisao: 1 },
              $set: {
                'participantes.$.presenca': {
                  entrada: reuniao.inicio,
                  situacao: SituacaoPresenca.CONFIRMADA,
                  marcada_por: OrigemPresenca.RESPONSAVEL,
                },
              },
            };
```

</details>

### RF-REU-09 — Consultar e compartilhar lista de presença

| Campo | Especificação |
| --- | --- |
| Função | Consultar e compartilhar lista de presença |
| Descrição | reuniao_id, titulo, inicio, fim, gerada_em e participantes. Lista exibida e texto disponível para compartilhar. |
| Entradas | id da reunião. |
| Origem | Participante da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reuniao_id, titulo, inicio, fim, gerada_em e participantes. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **GET /reunioes/:id/lista-presenca** → ReunioesController.gerarListaPresenca() → ReunioesService.gerarListaPresenca(). carregar() autoriza participação. Busca usuarios pelo $in dos participantes, selecionando nome. Percorre participantes na ordem armazenada e monta usuario_id, nome, convite, situacao (SEM_REGISTRO quando ausente), entrada, saida e minutos. Com saída usa max(0, floor((saida-entrada)/60000)); sem saída usa null. A função compartilhar() da tela monta texto com nome, situação e período e chama Share.share({message}). |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Lista exibida e texto disponível para compartilhar. |
| Efeitos colaterais | A lista de presença desta homolog não é exportada em PDF; PDF da ata e PDF individual são outros recursos. |

#### SD-REU-09

[Implementação de ReunioesService.gerarListaPresenca()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L903). Operações auxiliares chamadas pelo método: `carregar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Consultar e compartilhar lista de presença
    T->>T: api("/reunioes/:id/lista-presenca", "GET", corpo)
    Note over T,C: HTTP GET /reunioes/:id/lista-presenca, autenticação e DTO antes do controller
    T->>C: gerarListaPresenca(id, req)
    C->>S: gerarListaPresenca(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>D0: find({ _id: { $in: reuniao.participantes.map((p) => p.usuario_id) } })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-REU-10 — Anexar arquivo à reunião

| Campo | Especificação |
| --- | --- |
| Função | Anexar arquivo à reunião |
| Descrição | reunião atualizada com metadados do anexo. Arquivo disponível aos participantes. |
| Entradas | id e multipart/form-data no campo arquivo. |
| Origem | Criador da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião atualizada com metadados do anexo. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/anexos** → ReunioesController.adicionarAnexo() → ReunioesService.adicionarAnexo(). FileInterceptor limita o arquivo ao TAMANHO_MAXIMO_ANEXO. O serviço exige dono, reunião não cancelada e não encerrada; valida nome, tamanho, tipo e limite de anexos. Grava conteúdo no GridFS bucket anexos e metadados no array reunioes.anexos. O identificador do metadado é o mesmo do arquivo GridFS. Se a reunião mudar antes da associação, remove o arquivo enviado para evitar arquivo solto. |
| Pré-condição | Conta ativa, JWT válido e O identificador da conta corresponde a criada_por da reunião. |
| Pós-condição | Arquivo disponível aos participantes. |
| Efeitos colaterais | Cria documentos anexos.files e anexos.chunks. Os limites exatos constam no contrato de anexos. |

#### SD-REU-10

[Implementação de ReunioesService.adicionarAnexo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L1127). Operações auxiliares chamadas pelo método: `carregarComoDono()`, `exigirAnexosAbertos()`, `arquivos()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Criador da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Anexar arquivo à reunião
    T->>T: api("/reunioes/:id/anexos", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/anexos, autenticação e DTO antes do controller
    T->>C: adicionarAnexo(id, arquivo, req)
    C->>S: adicionarAnexo(id, arquivo, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregarComoDono(id, usuarioId)
    S->>S: exigirAnexosAbertos(reuniao)
    S->>S: arquivos()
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
          [`anexos.${MAXIMO_ANEXOS - 1}`]: { $exists: false },
        };

const argumento2 = {
          $push: {
            anexos: {
              _id: envio.id,
              nome,
              tipo: arquivo.mimetype,
              tamanho: arquivo.size,
              enviado_em: new Date(),
            },
          },
        };
```

</details>

### RF-REU-11 — Baixar anexo

| Campo | Especificação |
| --- | --- |
| Função | Baixar anexo |
| Descrição | conteúdo binário do arquivo. Download autorizado iniciado. |
| Entradas | id e anexoId. |
| Origem | Participante da reunião. TelaReuniao / FormularioReuniao. |
| Saída | conteúdo binário do arquivo. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **GET /reunioes/:id/anexos/:anexoId** → ReunioesController.baixarAnexo() → ReunioesService.abrirAnexo(). abrirAnexo() exige participação e procura anexoId no array da reunião. Lê conteúdo do GridFS pelo mesmo ObjectId. O controller devolve StreamableFile com tipo, tamanho e Content-Disposition attachment, nome codificado em UTF-8. Não retorna base64 dentro da reunião. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Download autorizado iniciado. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-REU-11

[Implementação de ReunioesService.abrirAnexo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L1185). Operações auxiliares chamadas pelo método: `carregar()`, `buscarAnexo()`, `arquivos()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService

    Note over U,T: Baixar anexo
    T->>T: api("/reunioes/:id/anexos/:anexoId", "GET", corpo)
    Note over T,C: HTTP GET /reunioes/:id/anexos/:anexoId, autenticação e DTO antes do controller
    T->>C: baixarAnexo(id, anexoId, req)
    C->>S: abrirAnexo(id, anexoId, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: buscarAnexo(reuniao, anexoId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-REU-12 — Remover anexo

| Campo | Especificação |
| --- | --- |
| Função | Remover anexo |
| Descrição | reunião sem o anexo. Anexo removido. |
| Entradas | id e anexoId; confirmação na interface. |
| Origem | Criador da reunião. TelaReuniao / FormularioReuniao. |
| Saída | reunião sem o anexo. |
| Destino | TelaReuniao / FormularioReuniao; persistência somente quando descrita na Ação. |
| Ação | **DELETE /reunioes/:id/anexos/:anexoId** → ReunioesController.removerAnexo() → ReunioesService.removerAnexo(). Exige dono e anexos abertos, localiza metadado pelo ObjectId, retira a associação da reunião por escrita condicional e remove o arquivo do bucket GridFS. Não permite remover depois do fim da reunião. |
| Pré-condição | Conta ativa, JWT válido e O identificador da conta corresponde a criada_por da reunião. |
| Pós-condição | Anexo removido. |
| Efeitos colaterais | Conteúdo deixa de poder ser baixado. |

#### SD-REU-12

[Implementação de ReunioesService.removerAnexo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L1191). Operações auxiliares chamadas pelo método: `carregarComoDono()`, `exigirAnexosAbertos()`, `buscarAnexo()`, `arquivos()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Criador da reunião
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Remover anexo
    T->>T: api("/reunioes/:id/anexos/:anexoId", "DELETE", corpo)
    Note over T,C: HTTP DELETE /reunioes/:id/anexos/:anexoId, autenticação e DTO antes do controller
    T->>C: removerAnexo(id, anexoId, req)
    C->>S: removerAnexo(id, anexoId, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregarComoDono(id, usuarioId)
    S->>S: exigirAnexosAbertos(reuniao)
    S->>S: buscarAnexo(reuniao, anexoId)
    S->>D0: findOneAndUpdate(argumento1, { $pull: { anexos: { _id: anexo._id } } }, { returnDocument: 'after' })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

## Classes e componentes

O diagrama apresenta dependências de uso (seta tracejada). A composição dos subdocumentos e suas cardinalidades estão no modelo de dados. Telas React são componentes funcionais, não classes de domínio. As linhas de vida das sequências identificam componentes, módulos e instâncias das classes reais. A comunicação HTTP aparece como nota; a mensagem dirigida ao controller usa seu método TypeScript.

```mermaid
classDiagram
    class ReunioesController {
        +listar()
        +buscarPorId()
        +criar()
        +atualizar()
        +responderConvite()
        +marcarEntrada()
        +marcarSaida()
        +atualizarPresenca()
        +gerarListaPresenca()
        +adicionarAnexo()
        +baixarAnexo()
        +removerAnexo()
    }
    class ReunioesService {
        +listar()
        +buscarPorId()
        +criar()
        +atualizar()
        +responderConvite()
        +marcarEntrada()
        +marcarSaida()
        +atualizarPresenca()
        +gerarListaPresenca()
        +adicionarAnexo()
        +abrirAnexo()
        +removerAnexo()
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
    ReunioesController ..> ReunioesService : delega
    ReunioesService ..> Reuniao : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [ReunioesController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L43) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [ReunioesService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L71) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `listar()`, `criar()`, `buscarPorId()`, `atualizar()`, `responderConvite()`, `marcarEntrada()`, `marcarSaida()`, `atualizarPresenca()`, `gerarListaPresenca()`, `adicionarAnexo()`, `abrirAnexo()`, `removerAnexo()` |

[Reuniao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L226): Agendamento e agregado de participantes, anexos, presenças, atas e votações. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Reuniao](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `GET /reunioes` | [ReunioesController.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L48) → ReunioesService.listar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes` | [ReunioesController.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L61) → ReunioesService.criar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /reunioes/:id` | [ReunioesController.buscarPorId()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L70) → ReunioesService.buscarPorId() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /reunioes/:id` | [ReunioesController.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L74) → ReunioesService.atualizar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /reunioes/:id/convite` | [ReunioesController.responderConvite()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L82) → ReunioesService.responderConvite() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/entrada` | [ReunioesController.marcarEntrada()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L94) → ReunioesService.marcarEntrada() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/saida` | [ReunioesController.marcarSaida()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L98) → ReunioesService.marcarSaida() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /reunioes/:id/presencas/:usuarioId` | [ReunioesController.atualizarPresenca()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L102) → ReunioesService.atualizarPresenca() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /reunioes/:id/lista-presenca` | [ReunioesController.gerarListaPresenca()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L117) → ReunioesService.gerarListaPresenca() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/anexos` | [ReunioesController.adicionarAnexo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L125) → ReunioesService.adicionarAnexo() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /reunioes/:id/anexos/:anexoId` | [ReunioesController.baixarAnexo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L138) → ReunioesService.abrirAnexo() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `DELETE /reunioes/:id/anexos/:anexoId` | [ReunioesController.removerAnexo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L156) → ReunioesService.removerAnexo() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |

### CreateReuniaoDto

[CreateReuniaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/create-reuniao.dto.ts#L14) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| convidados_ids | string[] | @ValidateIf((_, value) => value !== undefined); @IsArray({ message: 'Informe a lista de convidados' }); @ArrayUnique({ message: 'Não repita convidados' }); @IsMongoId({ each: true, message: 'Convidado inválido' }) |
| comissao_id | string | @IsMongoId({ message: 'Selecione uma comissão válida' }) |
| titulo | string | @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @IsString({ message: 'Informe o título' }); @MinLength(3, { message: 'Informe um título com pelo menos 3 caracteres' }); @MaxLength(120, { message: 'O título deve ter até 120 caracteres' }) |
| local | string | @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @ValidateIf((_, value) => value !== undefined && value !== ''); @IsString({ message: 'O local deve ser um texto' }); @MinLength(2, { message: 'O local deve ter pelo menos 2 caracteres' }); @MaxLength(120, { message: 'O local deve ter até 120 caracteres' }) |
| inicio | string | @IsISO8601({ strict: true }, { message: 'Informe um início válido' }) |
| fim | string | @IsISO8601({ strict: true }, { message: 'Informe um término válido' }) |
| dia_inteiro | boolean | @IsOptional(); @IsBoolean({ message: 'Informe se a reunião dura o dia inteiro' }) |
| pauta | string | @IsOptional(); @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @IsString({ message: 'A pauta deve ser um texto' }); @MaxLength(2000, { message: 'A pauta deve ter até 2000 caracteres' }) |

### UpdateReuniaoDto

[UpdateReuniaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/update-reuniao.dto.ts#L21) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| situacao | SituacaoReuniao.CANCELADA | @IsOptional(); @IsIn([SituacaoReuniao.CANCELADA], { message: 'A reunião só pode ser cancelada' }) |
| titulo | string | @IsOptional(); @Transform(aparar); @IsString({ message: 'Informe o título' }); @MinLength(3, { message: 'Informe um título com pelo menos 3 caracteres' }); @MaxLength(120, { message: 'O título deve ter até 120 caracteres' }) |
| local | string | @Transform(aparar); @ValidateIf((_, value) => value !== undefined && value !== ''); @IsString({ message: 'O local deve ser um texto' }); @MinLength(2, { message: 'O local deve ter pelo menos 2 caracteres' }); @MaxLength(120, { message: 'O local deve ter até 120 caracteres' }) |
| inicio | string | @IsOptional(); @IsISO8601({ strict: true }, { message: 'Informe um início válido' }) |
| fim | string | @IsOptional(); @IsISO8601({ strict: true }, { message: 'Informe um término válido' }) |
| dia_inteiro | boolean | @IsOptional(); @IsBoolean({ message: 'Informe se a reunião dura o dia inteiro' }) |
| pauta | string | @IsOptional(); @Transform(aparar); @IsString({ message: 'A pauta deve ser um texto' }); @MaxLength(2000, { message: 'A pauta deve ter até 2000 caracteres' }) |
| convidados_ids | string[] | @IsOptional(); @IsArray({ message: 'Informe a lista de convidados' }); @ArrayUnique({ message: 'Não repita convidados' }); @IsMongoId({ each: true, message: 'Convidado inválido' }) |

### ResponderConviteReuniaoDto

[ResponderConviteReuniaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/acoes-reuniao.dto.ts#L4) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| aceito | boolean | @IsBoolean({ message: 'Informe se o convite foi aceito' }) |

### AtualizarPresencaDto

[AtualizarPresencaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/acoes-reuniao.dto.ts#L9) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| situacao | SituacaoPresenca.CONFIRMADA &#124; SituacaoPresenca.RECUSADA | @IsIn([SituacaoPresenca.CONFIRMADA, SituacaoPresenca.RECUSADA], { message: 'A presença deve ser CONFIRMADA ou RECUSADA', }) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.

<details>
<summary>Argumentos utilizados nesta sequência</summary>

Os nomes abaixo abreviam expressões literais do método para manter o diagrama legível. Não são parâmetros adicionais da API. Encadeamentos de consulta como select(), populate(), sort(), lean() e exec() permanecem no método vinculado; filtros e ordenação estão descritos na Ação.

```typescript
const argumento1 = {
          _id: id,
          situacao: SituacaoReuniao.AGENDADA,
          'anexos._id': anexo._id,
        };
```

</details>
