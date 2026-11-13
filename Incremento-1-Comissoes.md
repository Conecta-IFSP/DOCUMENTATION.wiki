# Incremento 1 — Comissões e integrantes

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de comissões e integrantes. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Usuário comum | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Administrador da organização | Vínculo ADMIN/APROVADO dentro da organização; não é ADMIN_SISTEMA. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso COM, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-com-1.svg)

![Casos de uso COM, parte 2](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-com-2.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-COM-01 | Listar e filtrar comissões | Usuário comum | RF-COM-01 / SD-COM-01 |
| UC-COM-02 | Consultar minhas comissões na organização | Usuário comum | RF-COM-02 / SD-COM-02 |
| UC-COM-03 | Consultar comissão | Usuário comum | RF-COM-03 / SD-COM-03 |
| UC-COM-04 | Cadastrar comissão | Administrador da organização | RF-COM-04 / SD-COM-04 |
| UC-COM-05 | Editar ou reativar comissão | Administrador da organização | RF-COM-05 / SD-COM-05 |
| UC-COM-06 | Desativar comissão | Administrador da organização | RF-COM-06 / SD-COM-06 |
| UC-COM-07 | Adicionar integrante | Administrador da organização | RF-COM-07 / SD-COM-07 |
| UC-COM-08 | Substituir responsável | Administrador da organização | RF-COM-08 / SD-COM-08 |
| UC-COM-09 | Remover integrante | Administrador da organização | RF-COM-09 / SD-COM-09 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-COM-01 — Listar e filtrar comissões

| Campo | Especificação |
| --- | --- |
| Função | Listar e filtrar comissões |
| Descrição | comissões com _id, nome, descricao, ativo, organização, equipe e datas. Lista exibida sem alterar os registros. |
| Entradas | organizacao_id opcional; busca e situação na interface. |
| Origem | Usuário comum. TelaNovaComissao / TelaComissao. |
| Saída | comissões com _id, nome, descricao, ativo, organização, equipe e datas. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **GET /comissoes** → ComissoesController.listar() → ComissoesService.listar(). Com organizacao_id, exige vínculo APROVADO e organização APROVADA; administrador vê todas as suas comissões e membro vê somente aquelas com seu usuario_id na equipe. Sem parâmetro, busca as organizações aprovadas com $elemMatch do usuário, separa administradas e participadas e usa $or com $in. consultar(filtro) popula organizacao_id (nome, status), membros.usuario_id (nome, email, ativo) e ordena criado_em decrescente. Os filtros de texto/situação da tela atuam sobre o resultado já autorizado. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Lista exibida sem alterar os registros. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-COM-01

[Implementação de ComissoesService.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L216). Operações auxiliares chamadas pelo método: `autorizarLeitura()`, `consultar()`, `administra()`, `validarUsuario()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    Note over U,T: Listar e filtrar comissões
    T->>T: api("/comissoes", "GET", corpo)
    Note over T,C: HTTP GET /comissoes, autenticação e DTO antes do controller
    T->>C: listar(req, organizacaoId)
    C->>S: listar(req.usuario.sub, organizacaoId)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarUsuario(usuarioId)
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
        status: StatusOrganizacao.APROVADA,
        membros: {
          $elemMatch: {
            usuario_id: meuId,
            status: StatusMembroOrganizacao.APROVADO,
          },
        },
      };
```

</details>

### RF-COM-02 — Consultar minhas comissões na organização

| Campo | Especificação |
| --- | --- |
| Função | Consultar minhas comissões na organização |
| Descrição | organizacao {_id, nome} e comissoes {_id, nome, descricao, ativo, meu_papel}. Participações consultadas. |
| Entradas | organizacaoId na rota. |
| Origem | Usuário comum. TelaNovaComissao / TelaComissao. |
| Saída | organizacao {_id, nome} e comissoes {_id, nome, descricao, ativo, meu_papel}. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **GET /comissoes/minhas/:organizacaoId** → ComissoesController.listarMinhas() → ComissoesService.listarMinhas(). Exige usuário ativo e vínculo APROVADO em organização APROVADA. Busca comissoes por organizacao_id e membros.usuario_id, seleciona nome, descricao, ativo, membros e ordena nome crescente. Retorna meu_papel extraído do próprio vínculo, sem expor a equipe nesta resposta. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Participações consultadas. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-COM-02

[Implementação de ComissoesService.listarMinhas()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L139). Operações auxiliares chamadas pelo método: `validarId()`, `validarUsuario()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService
    participant D0 as Model<OrganizacaoDocument> (organizacaoModel)
    participant D1 as Model<ComissaoDocument> (comissaoModel)
    Note over U,T: Consultar minhas comissões na organização
    T->>T: api("/comissoes/minhas/:organizacaoId", "GET", corpo)
    Note over T,C: HTTP GET /comissoes/minhas/:organizacaoId, autenticação e DTO antes do controller
    T->>C: listarMinhas(organizacaoId, req)
    C->>S: listarMinhas(organizacaoId, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(organizacaoId)
    S->>S: validarUsuario(usuarioId)
    S->>D0: findById(organizacaoId)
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
        organizacao_id: organizacao._id,
        'membros.usuario_id': new Types.ObjectId(usuarioId),
      };
```

</details>

### RF-COM-03 — Consultar comissão

| Campo | Especificação |
| --- | --- |
| Função | Consultar comissão |
| Descrição | comissão com equipe populada. Detalhes exibidos. |
| Entradas | id da comissão. |
| Origem | Usuário comum. TelaNovaComissao / TelaComissao. |
| Saída | comissão com equipe populada. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **GET /comissoes/:id** → ComissoesController.buscarPorId() → ComissoesService.buscarPorId(). Valida ObjectId e existência. autorizarLeitura() exige organização aprovada e vínculo aprovado. Autoriza administrador da organização ou usuário presente na equipe; demais recebem 403. popular() carrega nome/status da organização e nome/email/ativo dos integrantes. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Detalhes exibidos. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-COM-03

[Implementação de ComissoesService.buscarPorId()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L257). Operações auxiliares chamadas pelo método: `validarId()`, `autorizarLeitura()`, `administra()`, `popular()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService
    participant D0 as Model<ComissaoDocument> (comissaoModel)
    Note over U,T: Consultar comissão
    T->>T: api("/comissoes/:id", "GET", corpo)
    Note over T,C: HTTP GET /comissoes/:id, autenticação e DTO antes do controller
    T->>C: buscarPorId(id, req)
    C->>S: buscarPorId(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
    S->>D0: findById(id)
    D0-->>S: retorno da operação
    S->>S: autorizarLeitura(comissao.organizacao_id.toString(), usuarioId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-COM-04 — Cadastrar comissão

| Campo | Especificação |
| --- | --- |
| Função | Cadastrar comissão |
| Descrição | comissão criada com organização e equipe populadas. Comissão ativa com um responsável. |
| Entradas | nome de 2–100 caracteres, descricao até 1000, organizacao_id e responsavel_id. |
| Origem | Administrador da organização. TelaNovaComissao / TelaComissao. |
| Saída | comissão criada com organização e equipe populadas. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **POST /comissoes** → ComissoesController.criar() → ComissoesService.criar(). autorizarOrganizacao() exige ADMIN/APROVADO na organização APROVADA. exigirElegivel() consulta os membros aprovados da organização e filtra usuarios ativos. create() grava nome, descricao, organizacao_id:ObjectId, ativo=true e uma única entrada em membros com usuario_id do responsável, papel=RESPONSAVEL e adicionado_em=agora. O validador do schema exige exatamente um responsável e IDs sem repetição. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Comissão ativa com um responsável. |
| Efeitos colaterais | criado_em e atualizado_em são preenchidos pelos timestamps. |

#### SD-COM-04

[Implementação de ComissoesService.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L193). Operações auxiliares chamadas pelo método: `autorizarOrganizacao()`, `exigirElegivel()`, `popular()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService
    participant D0 as Model<ComissaoDocument> (comissaoModel)
    Note over U,T: Cadastrar comissão
    T->>T: api("/comissoes", "POST", corpo)
    Note over T,C: HTTP POST /comissoes, autenticação e DTO antes do controller
    T->>C: criar(dto, req)
    C->>S: criar(dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: autorizarOrganizacao(dto.organizacao_id, usuarioId)
    S->>S: exigirElegivel(dto.organizacao_id, dto.responsavel_id, usuarioId)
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
      nome: dto.nome,
      descricao: dto.descricao,
      organizacao_id: new Types.ObjectId(dto.organizacao_id),
      membros: [
        {
          usuario_id: new Types.ObjectId(dto.responsavel_id),
          papel: PapelComissao.RESPONSAVEL,
          adicionado_em: new Date(),
        },
      ],
      ativo: true,
    };
```

</details>

### RF-COM-05 — Editar ou reativar comissão

| Campo | Especificação |
| --- | --- |
| Função | Editar ou reativar comissão |
| Descrição | comissão atualizada. Campos alterados; reativação só com equipe regular. |
| Entradas | id e nome/descricao/ativo opcionais; UpdateComissaoDto. |
| Origem | Administrador da organização. TelaNovaComissao / TelaComissao. |
| Saída | comissão atualizada. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /comissoes/:id** → ComissoesController.atualizar() → ComissoesService.atualizar(). autorizarComissao() verifica id, existência e administração da organização aprovada. Copia apenas nome, descricao, ativo enviados para dados e aplica findByIdAndUpdate(id,{$set:dados},{returnDocument:after, runValidators:true}). Se ativo=true, exigirResponsavelUnico() exige exatamente um RESPONSAVEL antes da escrita. Retorna comissão populada. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Campos alterados; reativação só com equipe regular. |
| Efeitos colaterais | Atualiza atualizado_em. |

#### SD-COM-05

[Implementação de ComissoesService.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L283). Operações auxiliares chamadas pelo método: `autorizarComissao()`, `exigirResponsavelUnico()`, `popular()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService
    participant D0 as Model<ComissaoDocument> (comissaoModel)
    Note over U,T: Editar ou reativar comissão
    T->>T: api("/comissoes/:id", "PATCH", corpo)
    Note over T,C: HTTP PATCH /comissoes/:id, autenticação e DTO antes do controller
    T->>C: atualizar(id, dto, req)
    C->>S: atualizar(id, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: autorizarComissao(id, usuarioId)
    S->>D0: findByIdAndUpdate(id, { $set: dados }, { returnDocument: 'after', runValidators: true })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-COM-06 — Desativar comissão

| Campo | Especificação |
| --- | --- |
| Função | Desativar comissão |
| Descrição | mensagem e comissao. Comissão inativa, ainda existente. |
| Entradas | id e confirmação. |
| Origem | Administrador da organização. TelaNovaComissao / TelaComissao. |
| Saída | mensagem e comissao. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **DELETE /comissoes/:id** → ComissoesController.remover() → ComissoesService.remover(). remover() chama atualizar(id,{ativo:false}, sub). A rota DELETE realiza desativação lógica e preserva a equipe. Também é possível enviar PATCH com ativo=false. As operações de adicionar/remover integrante verificam ativo e passam a recusar comissão inativa. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Comissão inativa, ainda existente. |
| Efeitos colaterais | Não apaga reuniões nem integrantes. |

#### SD-COM-06

[Implementação de ComissoesService.remover()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L301). Operações auxiliares chamadas pelo método: `atualizar()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService

    Note over U,T: Desativar comissão
    T->>T: api("/comissoes/:id", "DELETE", corpo)
    Note over T,C: HTTP DELETE /comissoes/:id, autenticação e DTO antes do controller
    T->>C: remover(id, req)
    C->>S: remover(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: atualizar(id, { ativo: false }, usuarioId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-COM-07 — Adicionar integrante

| Campo | Especificação |
| --- | --- |
| Função | Adicionar integrante |
| Descrição | comissão e equipe atualizadas. Candidato adicionado como MEMBRO. |
| Entradas | id e usuario_id; papel somente MEMBRO neste fluxo. |
| Origem | Administrador da organização. TelaNovaComissao / TelaComissao. |
| Saída | comissão e equipe atualizadas. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **POST /comissoes/:id/membros** → ComissoesController.adicionarMembro() → ComissoesService.adicionarMembro(). Exige administração, comissão ativa, responsável único e candidato ativo/aprovado na organização. Recusa duplicidade (409) e papel RESPONSAVEL (400). gravarEquipe() usa findOneAndUpdate com filtro {_id, ativo, membros:valorAnterior}, substitui membros pelo array acrescido e executa runValidators. Se a equipe mudou entre leitura e escrita, retorna 409. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Candidato adicionado como MEMBRO. |
| Efeitos colaterais | Registra adicionado_em. |

#### SD-COM-07

[Implementação de ComissoesService.adicionarMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L380). Operações auxiliares chamadas pelo método: `autorizarComissao()`, `exigirResponsavelUnico()`, `exigirElegivel()`, `gravarEquipe()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService

    Note over U,T: Adicionar integrante
    T->>T: api("/comissoes/:id/membros", "POST", corpo)
    Note over T,C: HTTP POST /comissoes/:id/membros, autenticação e DTO antes do controller
    T->>C: adicionarMembro(id, dto, req)
    C->>S: adicionarMembro(id, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: autorizarComissao(id, usuarioId)
    S->>S: exigirResponsavelUnico(comissao)
    S->>S: exigirElegivel(comissao.organizacao_id.toString(), dto.usuario_id, usuarioId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-COM-08 — Substituir responsável

| Campo | Especificação |
| --- | --- |
| Função | Substituir responsável |
| Descrição | comissão com exatamente um responsável. Responsabilidade transferida; anterior permanece MEMBRO. |
| Entradas | id e usuario_id do novo responsável. |
| Origem | Administrador da organização. TelaNovaComissao / TelaComissao. |
| Saída | comissão com exatamente um responsável. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /comissoes/:id/responsavel** → ComissoesController.definirResponsavel() → ComissoesService.definirResponsavel(). Exige administração e candidato elegível. Mapeia membros, atribui RESPONSAVEL ao alvo e MEMBRO a todos os outros; se necessário inclui o alvo. gravarEquipe() substitui o array em uma única escrita condicional com validação. Permite regularizar comissão inativa sem reativá-la. PATCH /comissoes/:id/membros/:usuarioId com papel RESPONSAVEL delega a esta operação após validar equipe. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Responsabilidade transferida; anterior permanece MEMBRO. |
| Efeitos colaterais | Links de presença emitidos pelo responsável anterior deixam de ser válidos. |

#### SD-COM-08

[Implementação de ComissoesService.definirResponsavel()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L354). Operações auxiliares chamadas pelo método: `autorizarComissao()`, `exigirElegivel()`, `gravarEquipe()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService

    Note over U,T: Substituir responsável
    T->>T: api("/comissoes/:id/responsavel", "PATCH", corpo)
    Note over T,C: HTTP PATCH /comissoes/:id/responsavel, autenticação e DTO antes do controller
    T->>C: definirResponsavel(id, dto, req)
    C->>S: definirResponsavel(id, dto.usuario_id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: autorizarComissao(id, usuarioId)
    S->>S: exigirElegivel(comissao.organizacao_id.toString(), membroId, usuarioId)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-COM-09 — Remover integrante

| Campo | Especificação |
| --- | --- |
| Função | Remover integrante |
| Descrição | comissão atualizada. Alvo retirado da equipe. |
| Entradas | id e usuarioId; confirmação. |
| Origem | Administrador da organização. TelaNovaComissao / TelaComissao. |
| Saída | comissão atualizada. |
| Destino | TelaNovaComissao / TelaComissao; persistência somente quando descrita na Ação. |
| Ação | **DELETE /comissoes/:id/membros/:usuarioId** → ComissoesController.removerMembro() → ComissoesService.removerMembro(). validarEquipe() exige comissão ativa, administração e alvo pertencente. exigirResponsavelUnico() protege a estrutura; recusa retirar RESPONSAVEL até sua substituição. Filtra o alvo do array em memória e gravarEquipe() aplica $set membros com comparação da equipe anterior. Não usa $pull neste fluxo atual. |
| Pré-condição | Conta ativa, JWT válido e Vínculo ADMIN com status APROVADO na organização selecionada. |
| Pós-condição | Alvo retirado da equipe. |
| Efeitos colaterais | Conta e vínculo com organização preservados. |

#### SD-COM-09

[Implementação de ComissoesService.removerMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L444). Operações auxiliares chamadas pelo método: `validarEquipe()`, `exigirResponsavelUnico()`, `gravarEquipe()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador da organização
    participant T as api (modulo do aplicativo)
    participant C as ComissoesController
    participant S as ComissoesService

    Note over U,T: Remover integrante
    T->>T: api("/comissoes/:id/membros/:usuarioId", "DELETE", corpo)
    Note over T,C: HTTP DELETE /comissoes/:id/membros/:usuarioId, autenticação e DTO antes do controller
    T->>C: removerMembro(id, usuarioId, req)
    C->>S: removerMembro(id, usuarioId, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarEquipe(id, membroId, usuarioId)
    S->>S: exigirResponsavelUnico(comissao)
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
    class ComissoesController {
        +listar()
        +listarMinhas()
        +buscarPorId()
        +criar()
        +atualizar()
        +remover()
        +adicionarMembro()
        +definirResponsavel()
        +removerMembro()
    }
    class ComissoesService {
        +listar()
        +listarMinhas()
        +buscarPorId()
        +criar()
        +atualizar()
        +remover()
        +adicionarMembro()
        +definirResponsavel()
        +removerMembro()
    }
    class Comissao {
        +string nome
        +string descricao
        +ObjectId organizacao_id
        +MembroComissao[] membros
        +boolean ativo
    }
    ComissoesController ..> ComissoesService : delega
    ComissoesService ..> Comissao : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [ComissoesController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L25) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [ComissoesService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.service.ts#L30) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `listarMinhas()`, `criar()`, `listar()`, `buscarPorId()`, `atualizar()`, `remover()`, `adicionarMembro()`, `definirResponsavel()`, `removerMembro()` |

[Comissao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/schemas/comissao.schema.ts#L36): Grupo de trabalho de uma organização, com estado ativo e equipe. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Comissao](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `GET /comissoes/minhas/:organizacaoId` | [ComissoesController.listarMinhas()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L30) → ComissoesService.listarMinhas() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /comissoes` | [ComissoesController.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L49) → ComissoesService.criar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /comissoes` | [ComissoesController.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L53) → ComissoesService.listar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `GET /comissoes/:id` | [ComissoesController.buscarPorId()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L60) → ComissoesService.buscarPorId() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /comissoes/:id` | [ComissoesController.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L64) → ComissoesService.atualizar() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `DELETE /comissoes/:id` | [ComissoesController.remover()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L72) → ComissoesService.remover() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /comissoes/:id/membros` | [ComissoesController.adicionarMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L76) → ComissoesService.adicionarMembro() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /comissoes/:id/responsavel` | [ComissoesController.definirResponsavel()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L99) → ComissoesService.definirResponsavel() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `DELETE /comissoes/:id/membros/:usuarioId` | [ComissoesController.removerMembro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/comissoes.controller.ts#L111) → ComissoesService.removerMembro() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |

### CreateComissaoDto

[CreateComissaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/dto/create-comissao.dto.ts#L9) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| nome | string | @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @IsString({ message: 'Informe o nome da comissão' }); @MinLength(2, { message: 'Informe um nome com pelo menos 2 caracteres' }); @MaxLength(100, { message: 'O nome deve ter até 100 caracteres' }) |
| descricao | string | @IsOptional(); @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @IsString({ message: 'A descrição deve ser um texto' }); @MaxLength(1000, { message: 'A descrição deve ter até 1000 caracteres' }) |
| organizacao_id | string | @IsMongoId({ message: 'Selecione uma organização válida' }) |
| responsavel_id | string | @IsMongoId({ message: 'Selecione um responsável válido' }) |

### UpdateComissaoDto

[UpdateComissaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/dto/update-comissao.dto.ts#L9) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| nome | string | @ValidateIf((_, value) => value !== undefined); @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @IsString({ message: 'Informe o nome da comissão' }); @MinLength(2, { message: 'Informe um nome com pelo menos 2 caracteres' }); @MaxLength(100, { message: 'O nome deve ter até 100 caracteres' }) |
| descricao | string | @ValidateIf((_, value) => value !== undefined); @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @IsString({ message: 'A descrição deve ser um texto' }); @MaxLength(1000, { message: 'A descrição deve ter até 1000 caracteres' }) |
| ativo | boolean | @ValidateIf((_, value) => value !== undefined); @IsBoolean({ message: 'Informe se a comissão está ativa' }) |

### AddMembroComissaoDto

[AddMembroComissaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/dto/add-membro-comissao.dto.ts#L5) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| usuario_id | string | @IsMongoId({ message: 'Selecione um usuário válido' }) |
| papel | PapelComissao | @IsOptional(); @IsEnum(PapelComissao, { message: 'Papel deve ser MEMBRO ou RESPONSAVEL' }) |

### DefinirResponsavelDto

[DefinirResponsavelDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/dto/definir-responsavel.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| usuario_id | string | @IsMongoId({ message: 'Selecione um responsável válido' }) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
