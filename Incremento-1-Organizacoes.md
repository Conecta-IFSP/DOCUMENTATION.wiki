# Incremento 1 — Organizações e vínculos

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de organizações e vínculos. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Usuário comum | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Usuário autenticado | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Administrador da organização | Vínculo ADMIN/APROVADO dentro da organização; não é ADMIN_SISTEMA. |
| Administrador do sistema | Conta tipo ADMIN_SISTEMA, voltada à administração global. Não recebe participação automática nas reuniões. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso ORG, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-org-1.svg)

![Casos de uso ORG, parte 2](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-org-2.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-ORG-01 | Cadastrar organização | Usuário comum | RF-ORG-01 / SD-ORG-01 |
| UC-ORG-02 | Pesquisar organizações | Usuário autenticado | RF-ORG-02 / SD-ORG-02 |
| UC-ORG-03 | Consultar organização e equipe | Administrador da organização | RF-ORG-03 / SD-ORG-03 |
| UC-ORG-04 | Autorizar ou atualizar organização | Administrador do sistema | RF-ORG-04 / SD-ORG-04 |
| UC-ORG-05 | Excluir organização revogada | Administrador do sistema | RF-ORG-05 / SD-ORG-05 |
| UC-ORG-06 | Solicitar entrada por código | Usuário comum | RF-ORG-06 / SD-ORG-06 |
| UC-ORG-07 | Renovar código de acesso | Administrador da organização | RF-ORG-07 / SD-ORG-07 |
| UC-ORG-08 | Analisar solicitação ou desfazer recusa | Administrador da organização | RF-ORG-08 / SD-ORG-08 |
| UC-ORG-09 | Alterar administradores da organização | Administrador da organização | RF-ORG-09 / SD-ORG-09 |
| UC-ORG-10 | Convidar usuário para organização | Administrador da organização | RF-ORG-10 / SD-ORG-10 |
| UC-ORG-11 | Responder convite de organização | Usuário comum | RF-ORG-11 / SD-ORG-11 |
| UC-ORG-12 | Remover vínculo da organização | Administrador da organização | RF-ORG-12 / SD-ORG-12 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-ORG-01 — Cadastrar organização

| Campo | Especificação |
| --- | --- |
| Função | Cadastrar organização |
| Descrição | organização criada, sem código de acesso. Organização aguarda autorização do administrador do sistema. |
| Entradas | nome, cidade, descricao opcional; CreateOrganizacaoDto. |
| Origem | Usuário comum. TelaOrganizacoes / TelaOrganizacao. |
| Saída | organização criada, sem código de acesso. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **POST /organizacoes** → OrganizacoesController.criar() → OrganizacoesService.criar(). Confere criador existente, trim nos textos e nome disponível por regex ancorada escapada, sem distinguir maiúsculas. Cria organizacoes com status=PENDENTE, criada_por e vínculo do criador ADMIN/APROVADO. O schema gera codigo_acesso de dez caracteres por randomInt; índice único impede repetição, com até cinco tentativas para colisão. Retira codigo_acesso da resposta. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Organização aguarda autorização do administrador do sistema. |
| Efeitos colaterais | Criador já é administrador do vínculo, mas a organização ainda não está aprovada. |

#### SD-ORG-01

[Implementação de OrganizacoesService.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L56). Operações auxiliares chamadas pelo método: `exigirNomeDisponivel()`, `codigoRepetido()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Cadastrar organização
    T->>T: api("/organizacoes", "POST", corpo)
    Note over T,C: HTTP POST /organizacoes, autenticação e DTO antes do controller
    T->>C: criar(createOrganizacaoDto, requisicao)
    C->>S: criar(createOrganizacaoDto, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findById(usuarioId)
    D0-->>S: retorno da operação
    S->>S: exigirNomeDisponivel(nome)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ORG-02 — Pesquisar organizações

| Campo | Especificação |
| --- | --- |
| Função | Pesquisar organizações |
| Descrição | lista autorizada e filtrada. Resultados exibidos sem alteração. |
| Entradas | busca opcional na query; até os primeiros 100 caracteres após trim. |
| Origem | Usuário autenticado. TelaOrganizacoes / TelaOrganizacao. |
| Saída | lista autorizada e filtrada. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **GET /organizacoes** → OrganizacoesController.listar() → OrganizacoesService.listar(). Escapa metacaracteres e aplica regex parcial sem distinguir maiúsculas sobre nome. ADMIN_SISTEMA consulta todas as organizações; usuário comum recebe apenas aquelas cujo membros.usuario_id corresponde ao seu ObjectId. Ordena criado_em decrescente. Para comum, projeta _id, nome, cidade, descricao, status e meu_vinculo {papel, status}; para administrador do sistema, popula criada_por com nome, email, tipo, ativo. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Resultados exibidos sem alteração. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-ORG-02

[Implementação de OrganizacoesService.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L139). Operações auxiliares chamadas pelo método: `escaparRegex()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário autenticado
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    Note over U,T: Pesquisar organizações
    T->>T: api("/organizacoes", "GET", corpo)
    Note over T,C: HTTP GET /organizacoes, autenticação e DTO antes do controller
    T->>C: listar(requisicao, busca)
    C->>S: listar(requisicao.usuario.tipo, requisicao.usuario.sub, busca)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: find(argumento1)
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
        'membros.usuario_id': new Types.ObjectId(usuarioId),
        ...porNome,
      };
```

</details>

### RF-ORG-03 — Consultar organização e equipe

| Campo | Especificação |
| --- | --- |
| Função | Consultar organização e equipe |
| Descrição | dados da organização, código de acesso e equipe. Detalhes exibidos somente ao administrador do vínculo. |
| Entradas | id da organização. |
| Origem | Administrador da organização. TelaOrganizacoes / TelaOrganizacao. |
| Saída | dados da organização, código de acesso e equipe. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **GET /organizacoes/:id** → OrganizacoesController.buscarPorId() → OrganizacoesService.buscarPorId(). exigirAdministrador(id, sub) exige vínculo ADMIN e APROVADO do solicitante. detalhes(id) faz findById, seleciona +codigo_acesso e popula criada_por e membros.usuario_id com nome, email, tipo, ativo. Esta rota não concede acesso só por ser ADMIN_SISTEMA. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Detalhes exibidos somente ao administrador do vínculo. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-ORG-03

[Implementação de OrganizacoesService.buscarPorId()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L179). Operações auxiliares chamadas pelo método: `exigirAdministrador()`, `detalhes()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService

    Note over U,T: Consultar organização e equipe
    T->>T: api("/organizacoes/:id", "GET", corpo)
    Note over T,C: HTTP GET /organizacoes/:id, autenticação e DTO antes do controller
    T->>C: buscarPorId(id, requisicao)
    C->>S: buscarPorId(id, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: exigirAdministrador(id, solicitanteId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ORG-04 — Autorizar ou atualizar organização

| Campo | Especificação |
| --- | --- |
| Função | Autorizar ou atualizar organização |
| Descrição | organização atualizada. Estado e campos persistidos; APROVADA libera os fluxos dependentes. |
| Entradas | id, nome/cidade/descricao/status opcionais; UpdateOrganizacaoDto. |
| Origem | Administrador do sistema. TelaOrganizacoes / TelaOrganizacao. |
| Saída | organização atualizada. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /organizacoes/:id** → OrganizacoesController.atualizar() → OrganizacoesService.atualizar(). AdminSistemaGuard exige tipo atual ADMIN_SISTEMA. Valida id, normaliza textos e verifica nome disponível ignorando o próprio id. findByIdAndUpdate(id, dados,{new:true, runValidators:true}) grava inclusive status PENDENTE/APROVADA/REVOGADA quando fornecido. Popula criador e membros; retorna 404 se ausente. |
| Pré-condição | Conta ativa, JWT válido e Conta com tipo ADMIN_SISTEMA. Tipo ADMIN_SISTEMA. |
| Pós-condição | Estado e campos persistidos; APROVADA libera os fluxos dependentes. |
| Efeitos colaterais | Revogação restringe operações que verificam status; não apaga dados. |

#### SD-ORG-04

[Implementação de OrganizacoesService.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L201). Operações auxiliares chamadas pelo método: `validarId()`, `exigirNomeDisponivel()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    Note over U,T: Autorizar ou atualizar organização
    T->>T: api("/organizacoes/:id", "PATCH", corpo)
    Note over T,C: HTTP PATCH /organizacoes/:id, autenticação e DTO antes do controller
    T->>C: atualizar(id, updateOrganizacaoDto)
    C->>S: atualizar(id, updateOrganizacaoDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
    S->>D0: findByIdAndUpdate(id, dados, { new: true, runValidators: true })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ORG-05 — Excluir organização revogada

| Campo | Especificação |
| --- | --- |
| Função | Excluir organização revogada |
| Descrição | mensagem de exclusão. Organização e comissões removidas. |
| Entradas | id e confirmação na interface. |
| Origem | Administrador do sistema. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem de exclusão. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **DELETE /organizacoes/:id** → OrganizacoesController.remover() → OrganizacoesService.remover(). Valida id, exige existência e deleteOne({_id:id, status:REVOGADA}); se deletedCount diferente de 1, retorna 409. Em seguida deleteMany({organizacao_id:ObjectId(id)}) remove comissões vinculadas. Não é transação e não há exclusão de reuniões ou anexos nesta função. |
| Pré-condição | Conta ativa, JWT válido e Conta com tipo ADMIN_SISTEMA. Tipo ADMIN_SISTEMA. |
| Pós-condição | Organização e comissões removidas. |
| Efeitos colaterais | Pode deixar reuniões históricas com referência à comissão indisponível; não descrevemos exclusão em cascata integral. |

#### SD-ORG-05

[Implementação de OrganizacoesService.remover()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L232). Operações auxiliares chamadas pelo método: `validarId()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    participant D1 as Model<ComissaoDocument> (comissaoModel)
    Note over U,T: Excluir organização revogada
    T->>T: api("/organizacoes/:id", "DELETE", corpo)
    Note over T,C: HTTP DELETE /organizacoes/:id, autenticação e DTO antes do controller
    T->>C: remover(id)
    C->>S: remover(id)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
    S->>D0: findById(id)
    D0-->>S: retorno da operação
    S->>D0: deleteOne({ _id: id, status: StatusOrganizacao.REVOGADA })
    D0-->>S: retorno da operação
    S->>D1: deleteMany({ organizacao_id: new Types.ObjectId(id) })
    D1-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ORG-06 — Solicitar entrada por código

| Campo | Especificação |
| --- | --- |
| Função | Solicitar entrada por código |
| Descrição | mensagem, vínculo e identificação da organização. Pedido disponível para análise do administrador. |
| Entradas | codigo de dez caracteres; EntrarComCodigoDto. |
| Origem | Usuário comum. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem, vínculo e identificação da organização. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **POST /organizacoes/entrar** → OrganizacoesController.entrarComCodigo() → OrganizacoesService.entrarComCodigo(). Converte código para maiúsculas, retira caracteres não alfanuméricos e consulta por igualdade de codigo_acesso e status=APROVADA. adicionarMembro() verifica usuario ativo, impede duplicação e usa updateOne com $push de vínculo MEMBRO/PENDENTE quando não existe. Se antes REJEITADO, reabrirSolicitacao() muda para PENDENTE e limpa aprovado_em. Código inválido retorna 404; convite ou solicitação já existente retorna 409. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Pedido disponível para análise do administrador. |
| Efeitos colaterais | Não concede acesso aprovado automaticamente. |

#### SD-ORG-06

[Implementação de OrganizacoesService.entrarComCodigo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L96). Operações auxiliares chamadas pelo método: `adicionarMembro()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService

    Note over U,T: Solicitar entrada por código
    T->>T: api("/organizacoes/entrar", "POST", corpo)
    Note over T,C: HTTP POST /organizacoes/entrar, autenticação e DTO antes do controller
    T->>C: entrarComCodigo(entrarDto, requisicao)
    C->>S: entrarComCodigo(entrarDto.codigo, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: adicionarMembro(organizacao._id.toString(), usuarioId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ORG-07 — Renovar código de acesso

| Campo | Especificação |
| --- | --- |
| Função | Renovar código de acesso |
| Descrição | mensagem e novo codigo_acesso. Código anterior deixa de localizar a organização. |
| Entradas | id da organização. |
| Origem | Administrador da organização. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem e novo codigo_acesso. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **POST /organizacoes/:id/codigo** → OrganizacoesController.gerarNovoCodigo() → OrganizacoesService.gerarNovoCodigo(). exigirAdministrador() autoriza o vínculo. gerarCodigoAcesso() usa alfabeto ABCDEFGHJKMNPQRSTUVWXYZ23456789 e dez posições. updateOne filtra _id e administrador ainda aprovado e aplica $set codigo_acesso; modifiedCount diferente de 1 retorna 409. Trata colisão de índice único com até cinco tentativas. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Código anterior deixa de localizar a organização. |
| Efeitos colaterais | Convites e membros existentes são preservados. |

#### SD-ORG-07

[Implementação de OrganizacoesService.gerarNovoCodigo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L117). Operações auxiliares chamadas pelo método: `exigirAdministrador()`, `administradorAprovado()`, `codigoRepetido()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService

    Note over U,T: Renovar código de acesso
    T->>T: api("/organizacoes/:id/codigo", "POST", corpo)
    Note over T,C: HTTP POST /organizacoes/:id/codigo, autenticação e DTO antes do controller
    T->>C: gerarNovoCodigo(id, requisicao)
    C->>S: gerarNovoCodigo(id, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: exigirAdministrador(id, solicitanteId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ORG-08 — Analisar solicitação ou desfazer recusa

| Campo | Especificação |
| --- | --- |
| Função | Analisar solicitação ou desfazer recusa |
| Descrição | mensagem, usuario_id, status. Vínculo analisado ou recusa desfeita. |
| Entradas | id, usuarioId, status APROVADO ou REJEITADO. |
| Origem | Administrador da organização. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem, usuario_id, status. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /organizacoes/:id/membros/:usuarioId** → OrganizacoesController.atualizarStatusMembro() → OrganizacoesService.atualizarStatusMembro(). Exige organização APROVADA e administrador aprovado. O alvo precisa estar PENDENTE; permite também REJEITADO→APROVADO. updateOne repete no filtro o vínculo do administrador e o estado anterior do alvo, com arrayFilters por usuario_id/status. Na aprovação define aprovado_em=agora; na rejeição remove a data. Conflito de estado retorna 409. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Vínculo analisado ou recusa desfeita. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-ORG-08

[Implementação de OrganizacoesService.atualizarStatusMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L316). Operações auxiliares chamadas pelo método: `validarId()`, `exigirAdministrador()`, `exigirOrganizacaoAprovada()`, `administradorAprovado()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    Note over U,T: Analisar solicitação ou desfazer recusa
    T->>T: api("/organizacoes/:id/membros/:usuarioId", "PATCH", corpo)
    Note over T,C: HTTP PATCH /organizacoes/:id/membros/:usuarioId, autenticação e DTO antes do controller
    T->>C: atualizarStatusMembro(id, usuarioId, updateStatusDto, requisicao)
    C->>S: atualizarStatusMembro(id, usuarioId, updateStatusDto, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
    S->>S: validarId(usuarioId)
    S->>S: exigirAdministrador(id, solicitanteId)
    S->>S: exigirOrganizacaoAprovada(organizacao)
    S->>D0: updateOne(argumento1, argumento2, argumento3)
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
          status: StatusOrganizacao.APROVADA,
          $and: [
            this.administradorAprovado(solicitanteId),
            {
              membros: {
                $elemMatch: {
                  usuario_id: new Types.ObjectId(usuarioId),
                  status: origem,
                },
              },
            },
          ],
        };

const argumento2 = updateStatusDto.status === StatusMembroOrganizacao.APROVADO
          ? {
              $set: {
                'membros.$[alvo].status': updateStatusDto.status,
                'membros.$[alvo].aprovado_em': new Date(),
              },
            }
          : {
              $set: { 'membros.$[alvo].status': updateStatusDto.status },
              $unset: { 'membros.$[alvo].aprovado_em': '' },
            };

const argumento3 = {
          arrayFilters: [
            {
              'alvo.usuario_id': new Types.ObjectId(usuarioId),
              'alvo.status': origem,
            },
          ],
        };
```

</details>

### RF-ORG-09 — Alterar administradores da organização

| Campo | Especificação |
| --- | --- |
| Função | Alterar administradores da organização |
| Descrição | mensagem, usuario_id, papel. Papel atualizado sem retirar o último administrador. |
| Entradas | id, usuarioId e papel ADMIN ou MEMBRO. |
| Origem | Administrador da organização. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem, usuario_id, papel. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /organizacoes/:id/membros/:usuarioId/papel** → OrganizacoesController.alterarPapelMembro() → OrganizacoesService.alterarPapelMembro(). Exige organização aprovada e alvo APROVADO. Recusa papel repetido. Para rebaixar ADMIN, exige outro administrador aprovado; repete essa condição na atualização atômica. Atualiza membros.$[alvo].papel com arrayFilters. Não limita a organização a um único administrador. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Papel atualizado sem retirar o último administrador. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-ORG-09

[Implementação de OrganizacoesService.alterarPapelMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L461). Operações auxiliares chamadas pelo método: `validarId()`, `exigirAdministrador()`, `exigirOrganizacaoAprovada()`, `vinculoDe()`, `administradorAprovado()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    Note over U,T: Alterar administradores da organização
    T->>T: api("/organizacoes/:id/membros/:usuarioId/papel", "PATCH", corpo)
    Note over T,C: HTTP PATCH /organizacoes/:id/membros/:usuarioId/papel, autenticação e DTO antes do controller
    T->>C: alterarPapelMembro(id, usuarioId, updatePapelDto, requisicao)
    C->>S: alterarPapelMembro(id, usuarioId, updatePapelDto, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(usuarioId)
    S->>S: exigirAdministrador(id, solicitanteId)
    S->>S: exigirOrganizacaoAprovada(organizacao)
    S->>S: vinculoDe(organizacao, usuarioId)
    S->>D0: updateOne({ _id: id, status: StatusOrganizacao.APROVADA, $and: condicoes }, { $set: { 'membros.$[alvo].papel': updatePapelDto.papel } }, argumento1)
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
const argumento1 = { arrayFilters: [{ 'alvo.usuario_id': alvo, 'alvo.status': StatusMembroOrganizacao.APROVADO }] };
```

</details>

### RF-ORG-10 — Convidar usuário para organização

| Campo | Especificação |
| --- | --- |
| Função | Convidar usuário para organização |
| Descrição | mensagem e usuário convidado {_id, nome, email}. Convite disponível no aplicativo. |
| Entradas | id e email. |
| Origem | Administrador da organização. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem e usuário convidado {_id, nome, email}. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **POST /organizacoes/:id/convites** → OrganizacoesController.convidarMembro() → OrganizacoesService.convidarMembro(). Procura usuario ativo por email normalizado e recusa ADMIN_SISTEMA. Vínculo APROVADO, PENDENTE ou CONVIDADO existente retorna 409. Para REJEITADO altera status para CONVIDADO; sem vínculo adiciona MEMBRO/CONVIDADO. A escrita repete as permissões do administrador e status da organização. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Convite disponível no aplicativo. |
| Efeitos colaterais | Não há envio de e-mail nesta função. |

#### SD-ORG-10

[Implementação de OrganizacoesService.convidarMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L529). Operações auxiliares chamadas pelo método: `exigirAdministrador()`, `exigirOrganizacaoAprovada()`, `vinculoDe()`, `administradorAprovado()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Convidar usuário para organização
    T->>T: api("/organizacoes/:id/convites", "POST", corpo)
    Note over T,C: HTTP POST /organizacoes/:id/convites, autenticação e DTO antes do controller
    T->>C: convidarMembro(id, convidarDto, requisicao)
    C->>S: convidarMembro(id, convidarDto, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: exigirAdministrador(id, solicitanteId)
    S->>S: exigirOrganizacaoAprovada(organizacao)
    S->>D0: findOne({ email, ativo: true })
    D0-->>S: retorno da operação
    S->>S: vinculoDe(organizacao, alvo.toString())
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ORG-11 — Responder convite de organização

| Campo | Especificação |
| --- | --- |
| Função | Responder convite de organização |
| Descrição | mensagem e aceito. Vínculo aprovado ou convite retirado. |
| Entradas | id e aceitar booleano. |
| Origem | Usuário comum. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem e aceito. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /organizacoes/:id/convite** → OrganizacoesController.responderConvite() → OrganizacoesService.responderConvite(). Busca vínculo do próprio sub com status CONVIDADO. Aceitar exige organização APROVADA e altera status para APROVADO com aprovado_em. Recusar executa $pull apenas desse convite. As escritas verificam que o convite ainda existe; alterações concorrentes retornam 409. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Vínculo aprovado ou convite retirado. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-ORG-11

[Implementação de OrganizacoesService.responderConvite()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L598). Operações auxiliares chamadas pelo método: `validarId()`, `vinculoDe()`, `exigirOrganizacaoAprovada()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    Note over U,T: Responder convite de organização
    T->>T: api("/organizacoes/:id/convite", "PATCH", corpo)
    Note over T,C: HTTP PATCH /organizacoes/:id/convite, autenticação e DTO antes do controller
    T->>C: responderConvite(id, responderDto, requisicao)
    C->>S: responderConvite(id, requisicao.usuario.sub, responderDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
    S->>S: validarId(usuarioId)
    S->>D0: findById(id)
    D0-->>S: retorno da operação
    S->>S: exigirOrganizacaoAprovada(organizacao)
    S->>D0: updateOne({ _id: id, status: StatusOrganizacao.APROVADA, ...convite }, argumento1, argumento2)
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
        $set: {
          'membros.$[alvo].status': StatusMembroOrganizacao.APROVADO,
          'membros.$[alvo].aprovado_em': new Date(),
        },
      };

const argumento2 = { arrayFilters: [{ 'alvo.usuario_id': alvo, 'alvo.status': StatusMembroOrganizacao.CONVIDADO }] };
```

</details>

### RF-ORG-12 — Remover vínculo da organização

| Campo | Especificação |
| --- | --- |
| Função | Remover vínculo da organização |
| Descrição | mensagem conforme membro, recusa ou convite removido. Usuário sem vínculo com a organização. |
| Entradas | id e usuarioId; confirmação na tela. |
| Origem | Administrador da organização. TelaOrganizacoes / TelaOrganizacao. |
| Saída | mensagem conforme membro, recusa ou convite removido. |
| Destino | TelaOrganizacoes / TelaOrganizacao; persistência somente quando descrita na Ação. |
| Ação | **DELETE /organizacoes/:id/membros/:usuarioId** → OrganizacoesController.removerMembro() → OrganizacoesService.removerMembro(). Exige administrador aprovado e organização APROVADA. Recusa remover ADMIN ou pedido ainda PENDENTE. Remove vínculo MEMBRO por $pull com filtro de estado e permissões; depois executa comissoes.updateMany por organizacao_id retirando o mesmo usuario_id das equipes. Esta segunda escrita não transfere automaticamente uma responsabilidade de comissão. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Usuário sem vínculo com a organização. |
| Efeitos colaterais | Pode retirar o responsável de uma comissão; a regularização exige definir outro responsável. |

#### SD-ORG-12

[Implementação de OrganizacoesService.removerMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L407). Operações auxiliares chamadas pelo método: `validarId()`, `exigirAdministrador()`, `exigirOrganizacaoAprovada()`, `vinculoDe()`, `administradorAprovado()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as OrganizacoesController
    participant S as OrganizacoesService
    participant D0 as Model<ComissaoDocument> (comissaoModel)
    Note over U,T: Remover vínculo da organização
    T->>T: api("/organizacoes/:id/membros/:usuarioId", "DELETE", corpo)
    Note over T,C: HTTP DELETE /organizacoes/:id/membros/:usuarioId, autenticação e DTO antes do controller
    T->>C: removerMembro(id, usuarioId, requisicao)
    C->>S: removerMembro(id, usuarioId, requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(usuarioId)
    S->>S: exigirAdministrador(id, solicitanteId)
    S->>S: exigirOrganizacaoAprovada(organizacao)
    S->>S: vinculoDe(organizacao, usuarioId)
    S->>D0: updateMany({ organizacao_id: new Types.ObjectId(id) }, { $pull: { membros: { usuario_id: new Types.ObjectId(usuarioId) } } })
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
    class OrganizacoesController {
        +criar()
        +listar()
        +buscarPorId()
        +atualizar()
        +remover()
        +entrarComCodigo()
        +gerarNovoCodigo()
        +atualizarStatusMembro()
        +alterarPapelMembro()
        +convidarMembro()
        +responderConvite()
        +removerMembro()
    }
    class OrganizacoesService {
        +criar()
        +listar()
        +buscarPorId()
        +atualizar()
        +remover()
        +entrarComCodigo()
        +gerarNovoCodigo()
        +atualizarStatusMembro()
        +alterarPapelMembro()
        +convidarMembro()
        +responderConvite()
        +removerMembro()
    }
    class Organizacao {
        +string nome
        +string cidade
        +string descricao
        +StatusOrganizacao status
        +ObjectId criada_por
        +string codigo_acesso
        +MembroOrganizacao[] membros
    }
    OrganizacoesController ..> OrganizacoesService : delega
    OrganizacoesService ..> Organizacao : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [OrganizacoesController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L32) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [OrganizacoesService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.service.ts#L43) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `criar()`, `listar()`, `buscarPorId()`, `atualizar()`, `remover()`, `entrarComCodigo()`, `gerarNovoCodigo()`, `removerMembro()`, `atualizarStatusMembro()`, `alterarPapelMembro()`, `convidarMembro()`, `responderConvite()` |

[Organizacao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/schemas/organizacao.schema.ts#L69): Instituição cadastrada, autorização global e equipe com vínculos próprios. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Organizacao](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `POST /organizacoes` | [OrganizacoesController.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L37) → OrganizacoesService.criar() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |
| `GET /organizacoes` | [OrganizacoesController.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L49) → OrganizacoesService.listar() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard) |
| `GET /organizacoes/:id` | [OrganizacoesController.buscarPorId()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L61) → OrganizacoesService.buscarPorId() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard) |
| `PATCH /organizacoes/:id` | [OrganizacoesController.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L69) → OrganizacoesService.atualizar() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(AdminSistemaGuard) |
| `DELETE /organizacoes/:id` | [OrganizacoesController.remover()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L78) → OrganizacoesService.remover() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(AdminSistemaGuard) |
| `POST /organizacoes/entrar` | [OrganizacoesController.entrarComCodigo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L84) → OrganizacoesService.entrarComCodigo() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |
| `POST /organizacoes/:id/codigo` | [OrganizacoesController.gerarNovoCodigo()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L93) → OrganizacoesService.gerarNovoCodigo() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |
| `DELETE /organizacoes/:id/membros/:usuarioId` | [OrganizacoesController.removerMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L102) → OrganizacoesService.removerMembro() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |
| `PATCH /organizacoes/:id/membros/:usuarioId` | [OrganizacoesController.atualizarStatusMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L112) → OrganizacoesService.atualizarStatusMembro() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |
| `PATCH /organizacoes/:id/membros/:usuarioId/papel` | [OrganizacoesController.alterarPapelMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L128) → OrganizacoesService.alterarPapelMembro() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |
| `POST /organizacoes/:id/convites` | [OrganizacoesController.convidarMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L144) → OrganizacoesService.convidarMembro() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |
| `PATCH /organizacoes/:id/convite` | [OrganizacoesController.responderConvite()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/organizacoes.controller.ts#L154) → OrganizacoesService.responderConvite() | @UseGuards(JwtAuthGuard, UsuarioAtivoGuard); @UseGuards(UsuarioComumGuard) |

### CreateOrganizacaoDto

[CreateOrganizacaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/dto/create-organizacao.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| nome | string | @IsString({ message: 'Informe o nome da organização' }); @MinLength(2, { message: 'O nome deve ter pelo menos 2 caracteres' }); @MaxLength(100, { message: 'O nome deve ter até 100 caracteres' }) |
| cidade | string | @IsString({ message: 'Informe a cidade' }); @MinLength(2, { message: 'Informe a cidade' }); @MaxLength(60, { message: 'A cidade deve ter no máximo 60 caracteres' }) |
| descricao | string | @IsOptional(); @IsString({ message: 'A descrição deve ser um texto' }); @MaxLength(200, { message: 'A descrição deve ter até 200 caracteres' }) |

### UpdateOrganizacaoDto

[UpdateOrganizacaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/dto/update-organizacao.dto.ts#L5) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| nome | string | @IsOptional(); @IsString({ message: 'Informe o nome da organização' }); @MinLength(2, { message: 'O nome deve ter pelo menos 2 caracteres' }); @MaxLength(100, { message: 'O nome deve ter até 100 caracteres' }) |
| cidade | string | @IsOptional(); @IsString({ message: 'Informe a cidade' }); @MinLength(2, { message: 'Informe a cidade' }); @MaxLength(60, { message: 'A cidade deve ter no máximo 60 caracteres' }) |
| descricao | string | @IsOptional(); @IsString({ message: 'A descrição deve ser um texto' }); @MaxLength(200, { message: 'A descrição deve ter até 200 caracteres' }) |
| status | StatusOrganizacao | @IsOptional(); @IsEnum(StatusOrganizacao, { message: 'Situação deve ser PENDENTE, APROVADA ou REVOGADA' }) |

### EntrarComCodigoDto

[EntrarComCodigoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/dto/update-status-membro.dto.ts#L22) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| codigo | string | @IsString({ message: 'Informe o código' }); @MaxLength(20, { message: 'Código inválido' }) |

### UpdateStatusMembroDto

[UpdateStatusMembroDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/dto/update-status-membro.dto.ts#L5) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| status | StatusMembroOrganizacao | @IsIn([StatusMembroOrganizacao.APROVADO, StatusMembroOrganizacao.REJEITADO], { message: 'Situação deve ser APROVADO ou REJEITADO', }) |

### UpdatePapelMembroDto

[UpdatePapelMembroDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/dto/update-status-membro.dto.ts#L12) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| papel | PapelOrganizacao | @IsEnum(PapelOrganizacao, { message: 'Papel deve ser ADMIN ou MEMBRO' }) |

### ConvidarMembroDto

[ConvidarMembroDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/dto/update-status-membro.dto.ts#L17) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |

### ResponderConviteDto

[ResponderConviteDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/dto/update-status-membro.dto.ts#L28) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| aceitar | boolean | @IsBoolean({ message: 'Informe se o convite foi aceito' }) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
