# Incremento 3 — Atas e aprovação

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de atas e aprovação. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Responsável da comissão | Papel RESPONSAVEL na equipe; chamado presidente nas telas. Não é automaticamente administrador da organização. |
| Participante incluído nos aprovadores | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Usuário comum | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Participante da reunião | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso ATA, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-ata-1.svg)

![Casos de uso ATA, parte 2](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-ata-2.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-ATA-01 | Salvar rascunho de ata | Responsável da comissão | RF-ATA-01 / SD-ATA-01 |
| UC-ATA-02 | Enviar ata para aprovação | Responsável da comissão | RF-ATA-02 / SD-ATA-02 |
| UC-ATA-03 | Aprovar ata | Participante incluído nos aprovadores | RF-ATA-03 / SD-ATA-03 |
| UC-ATA-04 | Reprovar ata | Participante incluído nos aprovadores | RF-ATA-04 / SD-ATA-04 |
| UC-ATA-05 | Criar nova versão de ata reprovada | Responsável da comissão | RF-ATA-05 / SD-ATA-05 |
| UC-ATA-06 | Consultar atas pendentes | Usuário comum | RF-ATA-06 / SD-ATA-06 |
| UC-ATA-07 | Consultar ata e histórico | Participante da reunião | RF-ATA-07 / SD-ATA-07 |
| UC-ATA-08 | Exportar PDF da ata | Participante da reunião | RF-ATA-08 / SD-ATA-08 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-ATA-01 — Salvar rascunho de ata

| Campo | Especificação |
| --- | --- |
| Função | Salvar rascunho de ata |
| Descrição | reunião com ata RASCUNHO. Texto salvo com nova versão. |
| Entradas | id, conteudo (20–20000 caracteres após trim), versao inteira >=0. |
| Origem | Responsável da comissão. TelaRegistrosReuniao. |
| Saída | reunião com ata RASCUNHO. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | **PATCH /reunioes/:id/ata** → ReunioesController.salvarAta() → ReunioesService.salvarAta(). carregar() exige participante; autorizarResponsavel() exige responsável atual da comissão ativa e vínculo aprovado na organização. exigirEncerrada() exige fim<=agora e não cancelada. Ata deve estar ausente/RASCUNHO, dto.versao deve ser igual à atual ou zero se ausente. Monta Ata com versão+1, autor_id, ObjectId, atualizada_em e aprovadores/avaliacoes vazios. gravarAta() compara a ata lida e presencas_revisao antes de aplicar $set ata; conflito retorna 409. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Texto salvo com nova versão. |
| Efeitos colaterais | A versão de concorrência aumenta a cada salvamento. |

#### SD-ATA-01

[Implementação de ReunioesService.salvarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L660). Operações auxiliares chamadas pelo método: `carregar()`, `autorizarResponsavel()`, `exigirEncerrada()`, `gravarAta()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService

    Note over U,T: Salvar rascunho de ata
    T->>T: api("/reunioes/:id/ata", "PATCH", corpo)
    Note over T,C: HTTP PATCH /reunioes/:id/ata, autenticação e DTO antes do controller
    T->>C: salvarAta(id, dto, req)
    C->>S: salvarAta(id, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: autorizarResponsavel(reuniao.comissao_id.toString(), usuarioId, 'escrever a ata')
    S->>S: exigirEncerrada(reuniao)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ATA-02 — Enviar ata para aprovação

| Campo | Especificação |
| --- | --- |
| Função | Enviar ata para aprovação |
| Descrição | reunião com ata enviada ou já aprovada. Aprovadores fixados para essa versão. |
| Entradas | id, versao e prazo_horas 24,72 ou168. |
| Origem | Responsável da comissão. TelaRegistrosReuniao. |
| Saída | reunião com ata enviada ou já aprovada. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/ata/publicar** → ReunioesController.publicarAta() → ReunioesService.publicarAta(). Exige responsável, reunião encerrada, rascunho e versão igual. Seleciona aprovadores a partir dos participantes cuja presenca.situacao=CONFIRMADA; exige pelo menos um. Define enviada_em, atualizada_em, prazo=agora+prazo_horas e EM_APROVACAO. Se o remetente está entre os presentes, registra sua aprovação. concluirSeAprovada() pode aprovar imediatamente se todos já aprovaram. gravarAta() compara ata e revisão das presenças. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Aprovadores fixados para essa versão. |
| Efeitos colaterais | Presenças ficam bloqueadas após envio; prazo é informativo no backend atual, que não recusa avaliação só por expiração. |

#### SD-ATA-02

[Implementação de ReunioesService.publicarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L693). Operações auxiliares chamadas pelo método: `carregar()`, `autorizarResponsavel()`, `exigirEncerrada()`, `gravarAta()`, `concluirSeAprovada()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService

    Note over U,T: Enviar ata para aprovação
    T->>T: api("/reunioes/:id/ata/publicar", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/ata/publicar, autenticação e DTO antes do controller
    T->>C: publicarAta(id, dto, req)
    C->>S: publicarAta(id, dto, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: autorizarResponsavel(reuniao.comissao_id.toString(), usuarioId, 'escrever a ata')
    S->>S: exigirEncerrada(reuniao)
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ATA-03 — Aprovar ata

| Campo | Especificação |
| --- | --- |
| Função | Aprovar ata |
| Descrição | reunião com avaliação e eventual numeração final. Decisão registrada. |
| Entradas | id e versao. |
| Origem | Participante incluído nos aprovadores. TelaRegistrosReuniao. |
| Saída | reunião com avaliação e eventual numeração final. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/ata/aprovar** → ReunioesController.aprovarAta() → ReunioesService.aprovarAta(). aprovarAta() chama avaliarAta() com decisao=APROVADA. Exige reunião encerrada, versão igual, usuario_id em aprovadores e estado EM_APROVACAO; decisão idêntica repetida devolve a reunião, decisão diferente já registrada é recusada. Acrescenta AvaliacaoAta com usuario_id e em. Se todos aprovaram, define APROVADA, aprovada_em, ano em America/Sao_Paulo e numero pelo contador atas:comissaoId:ano com $inc valor:1 e upsert. Depois grava a ata condicionalmente. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Decisão registrada. |
| Efeitos colaterais | Numeração é sequencial por comissão/ano, primeiro número 1; pode haver lacuna se contador avançar e a gravação da ata conflitar. |

#### SD-ATA-03

[Implementação de ReunioesService.aprovarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L740). Operações auxiliares chamadas pelo método: `avaliarAta()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante incluído nos aprovadores
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    Note over U,T: Aprovar ata
    T->>T: api("/reunioes/:id/ata/aprovar", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/ata/aprovar, autenticação e DTO antes do controller
    T->>C: aprovarAta(id, dto, req)
    C->>S: aprovarAta(id, dto.versao, req.usuario.sub)
    Note over S: Regras, filtros e gravações detalhados no campo Ação de RF-ATA-03
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ATA-04 — Reprovar ata

| Campo | Especificação |
| --- | --- |
| Função | Reprovar ata |
| Descrição | reunião com ata reprovada e justificativa quando fornecida. Ata disponível para refazer pelo responsável. |
| Entradas | id, versao, trecho opcional até 20000, justificativa opcional até 500. |
| Origem | Participante incluído nos aprovadores. TelaRegistrosReuniao. |
| Saída | reunião com ata reprovada e justificativa quando fornecida. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/ata/reprovar** → ReunioesController.reprovarAta() → ReunioesService.reprovarAta(). avaliarAta() aplica as mesmas regras de autorização, versão e decisão única da aprovação. Se trecho foi informado, exige ata.conteudo.includes(trecho). Acrescenta avaliação REPROVADA com data e muda ata.situacao para REPROVADA; gravarAta() faz a escrita condicional. Uma reprovação já interrompe a aprovação dessa versão. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Ata disponível para refazer pelo responsável. |
| Efeitos colaterais | Texto não é alterado nesta operação. |

#### SD-ATA-04

[Implementação de ReunioesService.reprovarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L746). Operações auxiliares chamadas pelo método: `avaliarAta()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante incluído nos aprovadores
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    Note over U,T: Reprovar ata
    T->>T: api("/reunioes/:id/ata/reprovar", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/ata/reprovar, autenticação e DTO antes do controller
    T->>C: reprovarAta(id, dto, req)
    C->>S: reprovarAta(id, dto, req.usuario.sub)
    Note over S: Regras, filtros e gravações detalhados no campo Ação de RF-ATA-04
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-ATA-05 — Criar nova versão de ata reprovada

| Campo | Especificação |
| --- | --- |
| Função | Criar nova versão de ata reprovada |
| Descrição | reunião com novo rascunho e histórico. Correção permitida sem apagar a ata anterior. |
| Entradas | id; confirmação na interface. |
| Origem | Responsável da comissão. TelaRegistrosReuniao. |
| Saída | reunião com novo rascunho e histórico. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | **POST /reunioes/:id/ata/nova** → ReunioesController.refazerAta() → ReunioesService.refazerAta(). Exige reunião encerrada, responsável atual e ata REPROVADA. findOneAndUpdate filtra _id, situacao=AGENDADA e ata lida. Faz $push da versão anterior em atas_canceladas, marcando CANCELADA e cancelada_em, e $set de novo RASCUNHO com mesmo texto, versao+1, autor atual e listas de aprovação vazias. |
| Pré-condição | Conta ativa, JWT válido e Vínculo RESPONSAVEL na comissão da operação; demais condições de organização, atividade e horário constam na Ação. |
| Pós-condição | Correção permitida sem apagar a ata anterior. |
| Efeitos colaterais | Histórico embutido cresce a cada refação. |

#### SD-ATA-05

[Implementação de ReunioesService.refazerAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L836). Operações auxiliares chamadas pelo método: `carregar()`, `autorizarResponsavel()`, `exigirEncerrada()`, `responder()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Responsável da comissão
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Criar nova versão de ata reprovada
    T->>T: api("/reunioes/:id/ata/nova", "POST", corpo)
    Note over T,C: HTTP POST /reunioes/:id/ata/nova, autenticação e DTO antes do controller
    T->>C: refazerAta(id, req)
    C->>S: refazerAta(id, req.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: carregar(id, usuarioId)
    S->>S: autorizarResponsavel(reuniao.comissao_id.toString(), usuarioId, 'escrever a ata')
    S->>S: exigirEncerrada(reuniao)
    S->>D0: findOneAndUpdate({ _id: reuniao._id, situacao: SituacaoReuniao.AGENDADA, ata }, argumento1, { returnDocument: 'after', runValidators: true })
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
          $push: {
            atas_canceladas: {
              ...comoObjeto(ata),
              situacao: SituacaoAta.CANCELADA,
              cancelada_em: agora,
            },
          },
          $set: {
            ata: {
              conteudo: ata.conteudo,
              versao: ata.versao + 1,
              situacao: SituacaoAta.RASCUNHO,
              autor_id: new Types.ObjectId(usuarioId),
              atualizada_em: agora,
              aprovadores: [],
              avaliacoes: [],
            },
          },
        };
```

</details>

### RF-ATA-06 — Consultar atas pendentes

| Campo | Especificação |
| --- | --- |
| Função | Consultar atas pendentes |
| Descrição | _id, titulo, comissao_id com nome, situação e prazo. Pendências exibidas na tela inicial. |
| Entradas | JWT do próprio usuário. |
| Origem | Usuário comum. TelaRegistrosReuniao. |
| Saída | _id, titulo, comissao_id com nome, situação e prazo. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | **GET /reunioes/atas/pendentes** → ReunioesController.atasPendentes() → ReunioesService.atasPendentes(). Busca reunioes AGENDADA com uma de duas condições: ata EM_APROVACAO contendo o usuário em aprovadores e sem avaliação dele; ou ata REPROVADA cujo autor_id é o usuário. Seleciona titulo, comissao_id, ata.situacao, ata.prazo, popula nome da comissão e ordena ata.prazo crescente. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Pendências exibidas na tela inicial. |
| Efeitos colaterais | Não envia push ao sistema operacional. |

#### SD-ATA-06

[Implementação de ReunioesService.atasPendentes()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L881). Operações auxiliares chamadas pelo método: `validarUsuario()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário comum
    participant T as api (modulo do aplicativo)
    participant C as ReunioesController
    participant S as ReunioesService
    participant D0 as Model<ReuniaoDocument> (reuniaoModel)
    Note over U,T: Consultar atas pendentes
    T->>T: api("/reunioes/atas/pendentes", "GET", corpo)
    Note over T,C: HTTP GET /reunioes/atas/pendentes, autenticação e DTO antes do controller
    T->>C: atasPendentes(req)
    C->>S: atasPendentes(req.usuario.sub)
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
        situacao: SituacaoReuniao.AGENDADA,
        $or: [
          {
            'ata.situacao': SituacaoAta.EM_APROVACAO,
            'ata.aprovadores': eu,
            'ata.avaliacoes.usuario_id': { $ne: eu },
          },
          { 'ata.situacao': SituacaoAta.REPROVADA, 'ata.autor_id': eu },
        ],
      };
```

</details>

### RF-ATA-07 — Consultar ata e histórico

| Campo | Especificação |
| --- | --- |
| Função | Consultar ata e histórico |
| Descrição | texto, estado, versão, prazo, aprovações, histórico e diferenças. Ata consultada sem gravar. |
| Entradas | id e reunião carregada por GET /reunioes/:id. |
| Origem | Participante da reunião. TelaRegistrosReuniao. |
| Saída | texto, estado, versão, prazo, aprovações, histórico e diferenças. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | TelaRegistrosReuniao.carregar() consulta a reunião autorizada. Exibe ata vigente, aprovadores, decisões e atas_canceladas. situacaoDaAta() calcula rótulos e mudancas(textoAnterior, conteudo) identifica trechos inseridos/removidos para comparação visual. O acesso é o mesmo de consultar a reunião, sem uma coleção separada de atas. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Ata consultada sem gravar. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-ATA-07

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as TelaRegistrosReuniao
    participant S as api
    Note over U,T: Consultar ata e histórico
    T->>S: api("/reunioes/" + id)
    Note over T,S: GET /reunioes/:id, carregar autoriza o participante
    S-->>T: resultado ou erro
    Note over T: Ata consultada sem gravar.
```

### RF-ATA-08 — Exportar PDF da ata

| Campo | Especificação |
| --- | --- |
| Função | Exportar PDF da ata |
| Descrição | PDF ou diálogo de impressão. Documento disponibilizado ao usuário. |
| Entradas | Reuniao com ata APROVADA. |
| Origem | Participante da reunião. TelaRegistrosReuniao. |
| Saída | PDF ou diálogo de impressão. |
| Destino | TelaRegistrosReuniao; persistência somente quando descrita na Ação. |
| Ação | baixarPdf() chama compartilharPdfAta(reuniao). htmlDaAta() escapa texto e monta documento A4. No dispositivo, Print.printToFileAsync gera o arquivo, File.move() dá o nome ata-numero-ano.pdf e Sharing.shareAsync abre o compartilhamento. Na web utiliza Print.printAsync({html}); a renderização deve ser verificada no navegador, pois esse caminho é diferente da janela própria do relatório individual. |
| Pré-condição | Conta ativa, JWT válido e O usuario_id da conta consta em participantes da reunião consultada. |
| Pós-condição | Documento disponibilizado ao usuário. |
| Efeitos colaterais | Arquivo temporário em cache; nenhum dado novo no banco. |

#### SD-ATA-08

```mermaid
sequenceDiagram
    autonumber
    actor U as Participante da reunião
    participant T as TelaRegistrosReuniao
    participant S as pdfAta
    Note over U,T: Exportar PDF da ata
    T->>S: compartilharPdfAta(reuniao)
    Note over T,S: htmlDaAta() prepara o documento, Print e Sharing tratam a saída
    S-->>T: resultado ou erro
    Note over T: Documento disponibilizado ao usuário.
```

## Classes e componentes

O diagrama apresenta dependências de uso (seta tracejada). A composição dos subdocumentos e suas cardinalidades estão no modelo de dados. Telas React são componentes funcionais, não classes de domínio. As linhas de vida das sequências identificam componentes, módulos e instâncias das classes reais. A comunicação HTTP aparece como nota; a mensagem dirigida ao controller usa seu método TypeScript.

```mermaid
classDiagram
    class ReunioesController {
        +salvarAta()
        +publicarAta()
        +aprovarAta()
        +reprovarAta()
        +refazerAta()
        +atasPendentes()
    }
    class ReunioesService {
        +salvarAta()
        +publicarAta()
        +aprovarAta()
        +reprovarAta()
        +refazerAta()
        +atasPendentes()
    }
    class Ata {
        +string conteudo
        +number versao
        +SituacaoAta situacao
        +ObjectId autor_id
        +Date atualizada_em
        +Date enviada_em
        +Date prazo
        +ObjectId[] aprovadores
        +AvaliacaoAta[] avaliacoes
        +number numero
        +number ano
        +Date aprovada_em
        +Date cancelada_em
    }
    ReunioesController ..> ReunioesService : delega
    ReunioesService ..> Ata : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [ReunioesController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L43) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [ReunioesService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.service.ts#L71) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `atasPendentes()`, `salvarAta()`, `publicarAta()`, `reprovarAta()`, `refazerAta()`, `aprovarAta()` |

[Ata](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L114): Texto versionado da reunião e seu processo de aprovação. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Ata](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `GET /reunioes/atas/pendentes` | [ReunioesController.atasPendentes()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L66) → ReunioesService.atasPendentes() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `PATCH /reunioes/:id/ata` | [ReunioesController.salvarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L165) → ReunioesService.salvarAta() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/ata/publicar` | [ReunioesController.publicarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L174) → ReunioesService.publicarAta() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/ata/reprovar` | [ReunioesController.reprovarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L183) → ReunioesService.reprovarAta() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/ata/nova` | [ReunioesController.refazerAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L192) → ReunioesService.refazerAta() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |
| `POST /reunioes/:id/ata/aprovar` | [ReunioesController.aprovarAta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/reunioes.controller.ts#L197) → ReunioesService.aprovarAta() | @UseGuards(JwtAuthGuard, UsuarioComumGuard) |

### SalvarAtaDto

[SalvarAtaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/ata.dto.ts#L25) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| versao | number | @IsInt({ message: 'Informe a versão da ata' }); @Min(0, { message: 'Informe a versão da ata' }) |
| conteudo | string | @Transform(({ value }) => (typeof value === 'string' ? value.trim() : value)); @IsString({ message: 'Descreva a ata' }); @MinLength(20, { message: 'Descreva a ata com pelo menos 20 caracteres' }); @MaxLength(20000, { message: 'A ata deve ter no máximo 20000 caracteres' }) |

### EnviarAtaDto

[EnviarAtaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/ata.dto.ts#L33) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| versao | number | @IsInt({ message: 'Informe a versão da ata' }); @Min(0, { message: 'Informe a versão da ata' }) |
| prazo_horas | number | @IsIn(PRAZOS_ATA_HORAS, { message: 'Escolha um prazo de 24 horas, 3 dias ou 7 dias', }) |

### ReprovarAtaDto

[ReprovarAtaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/ata.dto.ts#L40) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| versao | number | @IsInt({ message: 'Informe a versão da ata' }); @Min(0, { message: 'Informe a versão da ata' }) |
| trecho | string | @IsOptional(); @Transform(textoOpcional); @IsString({ message: 'Trecho inválido' }); @MaxLength(20000, { message: 'Trecho inválido' }) |
| justificativa | string | @IsOptional(); @Transform(textoOpcional); @IsString({ message: 'Justificativa inválida' }); @MaxLength(500, { message: 'A justificativa deve ter no máximo 500 caracteres', }) |

### VersaoAtaDto

[VersaoAtaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/dto/ata.dto.ts#L19) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| versao | number | @IsInt({ message: 'Informe a versão da ata' }); @Min(0, { message: 'Informe a versão da ata' }) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
