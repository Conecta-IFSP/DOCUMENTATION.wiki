# Incremento 3 — Notificações e presença por link

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de notificações e presença por link. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Usuário comum | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Responsável da comissão | Papel RESPONSAVEL na equipe; chamado presidente nas telas. Não é automaticamente administrador da organização. |
| Participante da reunião | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso PRE, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-pre-1.svg)

![Casos de uso PRE, parte 2](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-pre-2.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-PRE-01 | Consultar notificações | Usuário comum | RF-PRE-01 / SD-PRE-01 |
| UC-PRE-02 | Abrir e marcar notificação como lida | Usuário comum | RF-PRE-02 / SD-PRE-02 |
| UC-PRE-03 | Consultar gestão de presença | Responsável da comissão | RF-PRE-03 / SD-PRE-03 |
| UC-PRE-04 | Gerar link de presença | Responsável da comissão | RF-PRE-04 / SD-PRE-04 |
| UC-PRE-05 | Revogar link de presença | Responsável da comissão | RF-PRE-05 / SD-PRE-05 |
| UC-PRE-06 | Abrir link de presença | Participante da reunião | RF-PRE-06 / SD-PRE-06 |
| UC-PRE-07 | Confirmar entrada ou saída por link | Participante da reunião | RF-PRE-07 / SD-PRE-07 |
| UC-PRE-08 | Enviar solicitação de presença | Responsável da comissão | RF-PRE-08 / SD-PRE-08 |
| UC-PRE-09 | Corrigir horários de presença | Responsável da comissão | RF-PRE-09 / SD-PRE-09 |
| UC-PRE-10 | Consultar histórico de correções | Responsável da comissão | RF-PRE-10 / SD-PRE-10 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-PRE-01 — Consultar notificações

| Campo | Especificação |
| --- | --- |
| Função | Consultar notificações |
| Descrição | itens e nao_lidas. Central de avisos exibida. |
| Entradas | JWT do destinatário; sem filtro de outro usuário. |
| Origem | Usuário comum. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | itens e nao_lidas. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **GET /notificacoes** → NotificacoesController.listar() → NotificacoesService.listar(). listar() consulta reuniões em que o usuário é participante e sincroniza avisos de CONVITE, CANCELAMENTO, HORARIO e ATA. criar() usa updateOne com $setOnInsert e upsert por usuario_id+chave; índice único impede duplicação. Depois busca notificacoes do usuário, sem expiração ou com expira_em>agora, seleciona titulo, mensagem, destino, tipo, lida_em, criada_em, ordena criada_em/_id decrescentes e limita100. nao_lidas conta somente esse conjunto. O sininho consulta periodicamente quando ativo. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Central de avisos exibida. |
| Efeitos colaterais | A consulta pode criar avisos derivados ainda não persistidos; não é push do sistema operacional. |

#### SD-PRE-01

[Implementação de NotificacoesService.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacoes.service.ts#L23). Operações auxiliares chamadas pelo método: `criar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as NotificacoesController
    participant S as NotificacoesService
    participant D0 as Model<ReuniaoDocument> (reunioes)
    participant D1 as Model<NotificacaoDocument> (notificacoes)
    Note over U,T: Consultar notificações
    T->>T: api("/notificacoes", "GET", corpo)
    Note over T,C: HTTP GET /notificacoes, autenticação e DTO antes do controller
    T->>C: listar(req)
    C->>S: listar(req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: find({ 'participantes.usuario_id': { $in: [new Types.ObjectId(usuarioId), usuarioId] } })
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
const argumento1 = { usuario_id: new Types.ObjectId(usuarioId),
      $or: [{ expira_em: { $exists: false } }, { expira_em: { $gt: agora } }] };
```

</details>

### RF-PRE-02 — Abrir e marcar notificação como lida

| Campo | Especificação |
| --- | --- |
| Função | Abrir e marcar notificação como lida |
| Descrição | mensagem de leitura. Notificação lida e destino aberto. |
| Entradas | id da notificação. |
| Origem | Usuário comum. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | mensagem de leitura. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **PATCH /notificacoes/:id/lida** → NotificacoesController.ler() → NotificacoesService.ler(). ler() valida ObjectId e busca por _id e usuario_id do JWT. Ausência ou registro de outro usuário retorna404. Se lida_em está ausente, updateOne com essa mesma condição define agora. TelaNotificacoes.abrir(item) aguarda sucesso e navega apenas para destino iniciado por /presenca? ou /reunioes/. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Notificação lida e destino aberto. |
| Efeitos colaterais | Repetir não altera a primeira data de leitura. |

#### SD-PRE-02

[Implementação de NotificacoesService.ler()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacoes.service.ts#L52).

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as NotificacoesController
    participant S as NotificacoesService
    participant D0 as Model<NotificacaoDocument> (notificacoes)
    Note over U,T: Abrir e marcar notificação como lida
    T->>T: api("/notificacoes/:id/lida", "PATCH", corpo)
    Note over T,C: HTTP PATCH /notificacoes/:id/lida, autenticação e DTO antes do controller
    T->>C: ler(id, req)
    C->>S: ler(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findOne({ _id: id, usuario_id: new Types.ObjectId(usuarioId) })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-PRE-03 — Consultar gestão de presença

| Campo | Especificação |
| --- | --- |
| Função | Consultar gestão de presença |
| Descrição | autorizado, link_ativo, inicio, fim, participantes e revisao. Gestão exibida sem gerar link. |
| Entradas | id da reunião. |
| Origem | Responsável da comissão. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | autorizado, link_ativo, inicio, fim, participantes e revisao. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **GET /presencas/:id/gestao** → PresencasController.gestao() → PresencasService.gestao(). carregar(id, sub, true) exige usuário na comissão ativa com RESPONSAVEL e vínculo aprovado na organização aprovada. Retorna link_ativo apenas se emitido pelo responsável atual, datas iguais às atuais, fim futuro, reunião AGENDADA e ata ausente/RASCUNHO. Não devolve o código original, pois só o hash está persistido. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Gestão exibida sem gerar link. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-PRE-03

[Implementação de PresencasService.gestao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L61). Operações auxiliares chamadas pelo método: `carregar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService

    Note over U,T: Consultar gestão de presença
    T->>T: api("/presencas/:id/gestao", "GET", corpo)
    Note over T,C: HTTP GET /presencas/:id/gestao, autenticação e DTO antes do controller
    T->>C: gestao(id, req)
    C->>S: gestao(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId, true)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-PRE-04 — Gerar link de presença

| Campo | Especificação |
| --- | --- |
| Função | Gerar link de presença |
| Descrição | codigo, url, valido_de, expira_em. Novo link disponível ao responsável. |
| Entradas | id; confirmação se substituir link ativo. |
| Origem | Responsável da comissão. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | codigo, url, valido_de, expira_em. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **POST /presencas/:id/link** → PresencasController.gerar() → PresencasService.gerar(). Exige gestão autorizada, reunião editável e fim futuro. Gera randomBytes(32) em hexadecimal e persiste somente SHA-256 em acesso_presenca.hash, junto de inicio, fim, responsavel_id e criado_em. findOneAndUpdate compara _id, status, horário e ata; depois invalidarPresenca() expira avisos anteriores. Monta FRONTEND_URL/presenca?id=...&codigo=... e devolve código apenas nessa resposta. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Novo link disponível ao responsável. |
| Efeitos colaterais | Link anterior deixa de validar; exige FRONTEND_URL HTTP(S). |

#### SD-PRE-04

[Implementação de PresencasService.gerar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L70). Operações auxiliares chamadas pelo método: `carregar()`, `editavel()`, `url()`, `filtro()`, `hash()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService
    participant D0 as Model<ReuniaoDocument> (reunioes)
    participant D1 as NotificacoesService (notificacoes)
    Note over U,T: Gerar link de presença
    T->>T: api("/presencas/:id/link", "POST", corpo)
    Note over T,C: HTTP POST /presencas/:id/link, autenticação e DTO antes do controller
    T->>C: gerar(id, req)
    C->>S: gerar(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId, true)
    S->>S: editavel(r)
    S->>S: url(id, codigo)
    S->>D0: findOneAndUpdate(this.filtro(r), argumento1, { returnDocument: 'after' })
    D0-->>S: retorno da operação
    S->>D1: invalidarPresenca(id)
    D1-->>S: retorno da operação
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
const argumento1 = { $set: {
      acesso_presenca: { hash: this.hash(codigo), inicio: r.inicio, fim: r.fim, responsavel_id: usuarioId, criado_em: new Date() },
    } };
```

</details>

### RF-PRE-05 — Revogar link de presença

| Campo | Especificação |
| --- | --- |
| Função | Revogar link de presença |
| Descrição | mensagem de revogação. Link indisponível. |
| Entradas | id e confirmação. |
| Origem | Responsável da comissão. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | mensagem de revogação. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **DELETE /presencas/:id/link** → PresencasController.revogar() → PresencasService.revogar(). Autoriza responsável atual, aplica $unset acesso_presenca e expira notificações PRESENCA dessa reunião. Ausência de hash faz consultas/entradas futuras pelo link serem recusadas. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Link indisponível. |
| Efeitos colaterais | Presenças registradas são preservadas. |

#### SD-PRE-05

[Implementação de PresencasService.revogar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L83). Operações auxiliares chamadas pelo método: `carregar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService
    participant D0 as Model<ReuniaoDocument> (reunioes)
    participant D1 as NotificacoesService (notificacoes)
    Note over U,T: Revogar link de presença
    T->>T: api("/presencas/:id/link", "DELETE", corpo)
    Note over T,C: HTTP DELETE /presencas/:id/link, autenticação e DTO antes do controller
    T->>C: revogar(id, req)
    C->>S: revogar(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId, true)
    S->>D0: updateOne({ _id: id }, { $unset: { acesso_presenca: 1 } })
    D0-->>S: retorno da operação
    S->>D1: invalidarPresenca(id)
    D1-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-PRE-06 — Abrir link de presença

| Campo | Especificação |
| --- | --- |
| Função | Abrir link de presença |
| Descrição | titulo, comissao, inicio, fim, convite, presenca própria. Usuário pode confirmar entrada/saída na tela. |
| Entradas | id e codigo de 64 hexadecimais na query. |
| Origem | Participante da reunião. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | titulo, comissao, inicio, fim, convite, presenca própria. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **GET /presencas/:id/acesso** → PresencasController.consultar() → PresencasService.consultar(). carregar() exige comissão ativa, vínculo aprovado e convite para a reunião. validarLink() compara SHA-256, código emitido pelo responsável atual, início/fim originais, validade e ata editável. Retorna somente título, comissão, horários, convite e própria presença. Sem login, TelaPresenca oferece autenticação e preserva retorno por30min em conecta_retorno_presenca. Abrir o link não registra presença. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Usuário pode confirmar entrada/saída na tela. |
| Efeitos colaterais | Código transita na URL, devendo ser compartilhado apenas com convidados. |

#### SD-PRE-06

[Implementação de PresencasService.consultar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L89). Operações auxiliares chamadas pelo método: `carregar()`, `validarLink()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService

    Note over U,T: Abrir link de presença
    T->>T: api("/presencas/:id/acesso", "GET", corpo)
    Note over T,C: HTTP GET /presencas/:id/acesso, autenticação e DTO antes do controller
    T->>C: consultar(id, dto, req)
    C->>S: consultar(id, dto.codigo, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: validarLink(r, c, codigo)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-PRE-07 — Confirmar entrada ou saída por link

| Campo | Especificação |
| --- | --- |
| Função | Confirmar entrada ou saída por link |
| Descrição | mensagem de registro. Presença confirmada sem aprovação individual pelo presidente. |
| Entradas | id, codigo e acao ENTRADA ou SAIDA. |
| Origem | Participante da reunião. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | mensagem de registro. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **POST /presencas/:id/acesso** → PresencasController.registrar() → PresencasService.registrar(). Após autenticarComDispositivo() quando disponível, cliente envia ação. API repete permissões e validarLink(), exige ACEITO e horário em andamento. ENTRADA requer ausência de presença e grava CONFIRMADA/LINK com agora; SAIDA exige presença CONFIRMADA sem saída e grava agora. Escrita compara hash, horários, ata e estado do participante; $expr usa $$NOW para janela temporal e $inc presencas_revisao. Repetição/conflito retorna409. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Presença confirmada sem aprovação individual pelo presidente. |
| Efeitos colaterais | Biometria/PIN é confirmação local; no navegador usa sessão autenticada. |

#### SD-PRE-07

[Implementação de PresencasService.registrar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L95). Operações auxiliares chamadas pelo método: `carregar()`, `validarLink()`, `filtro()`, `hash()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService
    participant D0 as Model<ReuniaoDocument> (reunioes)
    Note over U,T: Confirmar entrada ou saída por link
    T->>T: api("/presencas/:id/acesso", "POST", corpo)
    Note over T,C: HTTP POST /presencas/:id/acesso, autenticação e DTO antes do controller
    T->>C: registrar(id, dto, req)
    C->>S: registrar(id, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: validarLink(r, c, dto.codigo)
    S->>D0: findOneAndUpdate(argumento1, { $set: alteracao, $inc: { presencas_revisao: 1 } }, { returnDocument: 'after', runValidators: true })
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
const argumento1 = { ...this.filtro(r),
      'acesso_presenca.hash': this.hash(dto.codigo), fim: r.fim, inicio: r.inicio,
      $expr: { $and: [{ $lte: ['$inicio', '$$NOW'] }, { $gt: ['$fim', '$$NOW'] }] },
      participantes: { $elemMatch: alvo },
    };
```

</details>

### RF-PRE-08 — Enviar solicitação de presença

| Campo | Especificação |
| --- | --- |
| Função | Enviar solicitação de presença |
| Descrição | mensagem de notificação ou resultado de envios. Solicitação disponibilizada pelo canal escolhido. |
| Entradas | id, codigo e canal APP ou EMAIL. |
| Origem | Responsável da comissão. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | mensagem de notificação ou resultado de envios. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **POST /presencas/:id/enviar** → PresencasController.enviar() → PresencasService.enviar(). Autoriza responsável e valida link. Seleciona participantes diferentes do remetente e convite não RECUSADO; busca usuarios ativos. APP grava Notificacao tipo PRESENCA com chave por reunião/hash/destinatário, destino contendo link e expira_em=fim. EMAIL exige MAIL_HOST/USER/PASS e envia texto pelo Nodemailer a cada destinatário; sem SMTP retorna503. Conta envios/falhas, sem afirmar entrega à caixa de entrada. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Solicitação disponibilizada pelo canal escolhido. |
| Efeitos colaterais | EMAIL pode ter sucesso parcial; APP é idempotente por destinatário/link. |

#### SD-PRE-08

[Implementação de PresencasService.enviar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L120). Operações auxiliares chamadas pelo método: `carregar()`, `validarLink()`, `url()`, `hash()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService
    participant D0 as Model<UsuarioDocument> (usuarios)
    participant D1 as ConfigService (config)
    Note over U,T: Enviar solicitação de presença
    T->>T: api("/presencas/:id/enviar", "POST", corpo)
    Note over T,C: HTTP POST /presencas/:id/enviar, autenticação e DTO antes do controller
    T->>C: enviar(id, dto, req)
    C->>S: enviar(id, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId, true)
    S->>S: validarLink(r, c, dto.codigo)
    S->>S: url(id, dto.codigo)
    S->>D0: find({ _id: { $in: ids }, ativo: true })
    D0-->>S: retorno da operação
    S->>D1: get('MAIL_HOST')
    D1-->>S: retorno da operação
    S->>D1: get('MAIL_USER')
    D1-->>S: retorno da operação
    S->>D1: get('MAIL_PASS')
    D1-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-PRE-09 — Corrigir horários de presença

| Campo | Especificação |
| --- | --- |
| Função | Corrigir horários de presença |
| Descrição | mensagem de correção. Horários corrigidos e auditáveis. |
| Entradas | id, usuarioId, revisao inteira>=0, entrada ISO, saida opcional, motivo5–500. |
| Origem | Responsável da comissão. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | mensagem de correção. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **PATCH /presencas/:id/horarios/:usuarioId** → PresencasController.corrigir() → PresencasService.corrigir(). Exige responsável, reunião editável e revisão igual. Confere participante, entrada e saída dentro do horário da reunião, sem futuro e saída>=entrada. Substitui presença por CONFIRMADA/RESPONSAVEL; saída omitida mantém registro sem saída. A escrita compara revisão, ata e valores anteriores, incrementa presencas_revisao e acrescenta histórico com participante, responsável, motivo, data, antes, depois. Conflito retorna409. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Horários corrigidos e auditáveis. |
| Efeitos colaterais | Disponível apenas antes de a ata sair de RASCUNHO. |

#### SD-PRE-09

[Implementação de PresencasService.corrigir()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L153). Operações auxiliares chamadas pelo método: `carregar()`, `editavel()`, `filtro()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService
    participant D0 as Model<ReuniaoDocument> (reunioes)
    Note over U,T: Corrigir horários de presença
    T->>T: api("/presencas/:id/horarios/:usuarioId", "PATCH", corpo)
    Note over T,C: HTTP PATCH /presencas/:id/horarios/:usuarioId, autenticação e DTO antes do controller
    T->>C: corrigir(id, alvo, dto, req)
    C->>S: corrigir(id, alvo, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId, true)
    S->>S: editavel(r)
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
const argumento1 = { ...this.filtro(r),
      ...((r.presencas_revisao ?? 0) === 0 ? { $or: [{ presencas_revisao: 0 }, { presencas_revisao: { $exists: false } }] } : { presencas_revisao: r.presencas_revisao }),
      participantes: { $elemMatch: filtroAlvo } };

const argumento2 = {
      $set: { 'participantes.$.presenca': depois },
      $inc: { presencas_revisao: 1 },
      $push: { historico_presencas: { participante_id: alvoId, responsavel_id: usuarioId, alterada_em: agora,
        motivo: dto.motivo, antes: antes ? { entrada: antes.entrada, saida: antes.saida, situacao: antes.situacao, marcada_por: antes.marcada_por } : null, depois } },
    };
```

</details>

### RF-PRE-10 — Consultar histórico de correções

| Campo | Especificação |
| --- | --- |
| Função | Consultar histórico de correções |
| Descrição | lista de correções com antes/depois, motivo, ator, data e participante. Histórico consultado. |
| Entradas | id. |
| Origem | Responsável da comissão. TelaNotificacoes / TelaGestaoPresenca. |
| Saída | lista de correções com antes/depois, motivo, ator, data e participante. |
| Destino | TelaNotificacoes / TelaGestaoPresenca; persistência somente quando descrita na Ação. |
| Ação | **GET /presencas/:id/historico** → PresencasController.historico() → PresencasService.historico(). carregar(id, sub, true) autoriza responsável. Consulta reunião com seleção explícita de historico_presencas e devolve os registros; o campo fica oculto nas consultas gerais. A tela mostra ordem inversa para trazer correções mais recentes primeiro. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Histórico consultado. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-PRE-10

[Implementação de PresencasService.historico()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L181). Operações auxiliares chamadas pelo método: `carregar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as PresencasController
    participant S as PresencasService
    participant D0 as Model<ReuniaoDocument> (reunioes)
    Note over U,T: Consultar histórico de correções
    T->>T: api("/presencas/:id/historico", "GET", corpo)
    Note over T,C: HTTP GET /presencas/:id/historico, autenticação e DTO antes do controller
    T->>C: historico(id, req)
    C->>S: historico(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId, true)
    S->>D0: findById(id)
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
    class NotificacoesController {
        +listar()
        +ler()
    }
    class PresencasController {
        +gestao()
        +gerar()
        +revogar()
        +consultar()
        +registrar()
        +enviar()
        +corrigir()
        +historico()
    }
    class NotificacoesService {
        +listar()
        +ler()
    }
    class PresencasService {
        +gestao()
        +gerar()
        +revogar()
        +consultar()
        +registrar()
        +enviar()
        +corrigir()
        +historico()
    }
    class Notificacao {
        +ObjectId usuario_id
        +string chave
        +string titulo
        +string mensagem
        +string destino
        +string tipo
        +Date lida_em
        +Date expira_em
        +Date criada_em
    }
    NotificacoesController ..> NotificacoesService : delega
    PresencasController ..> PresencasService : delega
    NotificacoesService ..> Notificacao : utiliza modelo
    PresencasService ..> Notificacao : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [NotificacoesController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacoes.controller.ts#L5) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [NotificacoesService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacoes.service.ts#L7) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `listar()`, `ler()` |
| [PresencasController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L6) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [PresencasService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.service.ts#L14) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `gestao()`, `gerar()`, `revogar()`, `consultar()`, `registrar()`, `enviar()`, `corrigir()`, `historico()` |

[Notificacao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacao.schema.ts#L4): Aviso privado de um destinatário, com destino de navegação e controle de leitura. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Notificacao](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `GET /notificacoes` | [NotificacoesController.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacoes.controller.ts#L9) → NotificacoesService.listar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /notificacoes/:id/lida` | [NotificacoesController.ler()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacoes.controller.ts#L10) → NotificacoesService.ler() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /presencas/:id/gestao` | [PresencasController.gestao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L10) → PresencasService.gestao() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /presencas/:id/link` | [PresencasController.gerar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L11) → PresencasService.gerar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `DELETE /presencas/:id/link` | [PresencasController.revogar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L12) → PresencasService.revogar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /presencas/:id/acesso` | [PresencasController.consultar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L13) → PresencasService.consultar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /presencas/:id/acesso` | [PresencasController.registrar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L14) → PresencasService.registrar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /presencas/:id/enviar` | [PresencasController.enviar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L15) → PresencasService.enviar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /presencas/:id/horarios/:usuarioId` | [PresencasController.corrigir()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L16) → PresencasService.corrigir() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /presencas/:id/historico` | [PresencasController.historico()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.controller.ts#L17) → PresencasService.historico() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |

### CodigoAcessoDto

[CodigoAcessoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| codigo | string | @Matches(/^[a-f0-9]{64}$/, { message: 'Link de presença inválido' }) |

### RegistrarAcessoDto

[RegistrarAcessoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.dto.ts#L6) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| codigo | string | @Matches(/^[a-f0-9]{64}$/, { message: 'Link de presença inválido' }) |
| acao | 'ENTRADA' &#124; 'SAIDA' | @IsIn(['ENTRADA', 'SAIDA']) |

### EnviarAcessoDto

[EnviarAcessoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.dto.ts#L9) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| codigo | string | @Matches(/^[a-f0-9]{64}$/, { message: 'Link de presença inválido' }) |
| canal | 'APP' &#124; 'EMAIL' | @IsIn(['APP', 'EMAIL']) |

### CorrigirHorarioDto

[CorrigirHorarioDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/presencas/presencas.dto.ts#L12) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| revisao | number | @IsInt(); @Min(0) |
| entrada | string | @IsISO8601({ strict: true }) |
| saida | string | @IsOptional(); @IsISO8601({ strict: true }) |
| motivo | string | @Transform(({ value }) => typeof value === 'string' ? value.trim() : value); @IsString(); @MinLength(5); @MaxLength(500) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
