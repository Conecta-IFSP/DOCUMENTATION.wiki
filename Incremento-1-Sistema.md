# Incremento 1 — Administração do sistema

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de administração do sistema. A referência é a homolog de 26/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Administrador do sistema | Conta tipo ADMIN_SISTEMA, voltada à administração global. Não recebe participação automática nas reuniões. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso SIS, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-sis-1.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-SIS-01 | Consultar estado do sistema | Administrador do sistema | RF-SIS-01 / SD-SIS-01 |
| UC-SIS-02 | Consultar indicadores administrativos | Administrador do sistema | RF-SIS-02 / SD-SIS-02 |
| UC-SIS-03 | Reinicializar dados do sistema | Administrador do sistema | RF-SIS-03 / SD-SIS-03 |
| UC-SIS-04 | Criar dados de demonstração | Administrador do sistema | RF-SIS-04 / SD-SIS-04 |
| UC-SIS-05 | Consultar informações do sistema | Administrador do sistema | RF-SIS-05 / SD-SIS-05 |

O diagrama acima mostra os quatro casos originais; o UC-SIS-05 (informações do sistema) foi acrescentado em 26/11/2026 e consta apenas na tabela.

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-SIS-01 — Consultar estado do sistema

| Campo | Especificação |
| --- | --- |
| Função | Consultar estado do sistema |
| Descrição | Métricas em tempo real do servidor, da API e do MongoDB. Estado exibido. |
| Entradas | Nenhuma entrada de negócio. |
| Origem | Administrador do sistema. TelaSistema. |
| Saída | servidor {memoria {total_mb, livre_mb, uso_percentual}, cpu {nucleos, uso_percentual}, tempo_ativo_segundos}, api {tempo_ativo_segundos}, banco_de_dados e verificado_em. banco_de_dados traz conectado, latencia_ms, armazenamento {dados_mb, ocupado_mb, indices_mb} e colecoes {usuarios, organizacoes, comissoes, reunioes}; se o banco não responde, traz apenas conectado=false. |
| Destino | TelaSistema; persistência somente quando descrita na Ação. |
| Ação | **GET /sistema/status** → SistemaController.status() → SistemaService.status(). Lê os.totalmem(), os.freemem(), os.cpus(), os.uptime() e process.uptime(). O uso de CPU vem de usoCpuPercentual(), que compara os tempos de os.cpus() em dois instantes separados por 200 ms, porque os.loadavg() retorna sempre 0 no Windows. infoBanco() mede a latência com o comando ping do MongoDB, lê dbStats (dataSize, storageSize e indexSize, convertidos para MB) e executa countDocuments() de usuarios, organizacoes, comissoes e reunioes em paralelo. Se a consulta ao banco falha, retorna conectado=false em vez de erro. conectado=true não é teste independente de todos os subsistemas. |
| Pré-condição | JWT válido com tipo ADMIN_SISTEMA. Tipo ADMIN_SISTEMA. |
| Pós-condição | Estado exibido. |
| Efeitos colaterais | Nenhuma alteração. |

#### SD-SIS-01

[Implementação de SistemaService.status()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.service.ts#L70). Operações auxiliares chamadas pelo método: `usoCpuPercentual()` e `infoBanco()`.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as SistemaController
    participant S as SistemaService
    Note over U,T: Consultar estado do sistema
    T->>T: api("/sistema/status", "GET", corpo)
    Note over T,C: HTTP GET /sistema/status, autenticação e DTO antes do controller
    T->>C: status()
    C->>S: status()
    Note over S: Regras, filtros e gravações detalhados no campo Ação de RF-SIS-01
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-SIS-02 — Consultar indicadores administrativos

| Campo | Especificação |
| --- | --- |
| Função | Consultar indicadores administrativos |
| Descrição | usuarios {total, ativos}, organizacoes {total, pendentes, aprovadas}, comissoes {total, ativas}, reunioes {total, agendadas, canceladas} e atas {total, em_aprovacao, aprovadas}. Indicadores exibidos. |
| Entradas | Nenhum filtro. |
| Origem | Administrador do sistema. TelaSistema. |
| Saída | usuarios {total, ativos}, organizacoes {total, pendentes, aprovadas}, comissoes {total, ativas}, reunioes {total, agendadas, canceladas} e atas {total, em_aprovacao, aprovadas}. |
| Destino | TelaSistema; persistência somente quando descrita na Ação. |
| Ação | **GET /sistema/relatorios** → SistemaController.relatorios() → SistemaService.relatorios(). Executa treze countDocuments em paralelo: total/ativos de usuarios, total/pendentes/aprovadas de organizacoes, total/ativas de comissoes, total/agendadas/canceladas de reunioes e, sobre o subdocumento ata das reuniões, o total (ata.situacao existe), as em aprovação e as aprovadas. Ativo usa igualdade true; status usa PENDENTE ou APROVADA; reunioes usa situacao AGENDADA ou CANCELADA; atas usa ata.situacao EM_APROVACAO ou APROVADA. Não calcula frequência de presença. |
| Pré-condição | Conta ativa, JWT válido e Conta com tipo ADMIN_SISTEMA. Tipo ADMIN_SISTEMA. |
| Pós-condição | Indicadores exibidos. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-SIS-02

[Implementação de SistemaService.relatorios()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.service.ts#L91).

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as SistemaController
    participant S as SistemaService
    Note over U,T: Consultar indicadores administrativos
    T->>T: api("/sistema/relatorios", "GET", corpo)
    Note over T,C: HTTP GET /sistema/relatorios, autenticação e DTO antes do controller
    T->>C: relatorios()
    C->>S: relatorios()
    Note over S: Regras, filtros e gravações detalhados no campo Ação de RF-SIS-02
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-SIS-03 — Reinicializar dados do sistema

| Campo | Especificação |
| --- | --- |
| Função | Reinicializar dados do sistema |
| Descrição | status=sistema_resetado e resetado_em. Coleções listadas esvaziadas; administradores do sistema preservados. |
| Entradas | Corpo JSON com confirmacao (deve ser exatamente RESET) e senha (a senha do administrador autenticado), conforme ResetarSistemaDto. |
| Origem | Administrador do sistema. TelaSistema. |
| Saída | status=sistema_resetado e resetado_em. |
| Destino | TelaSistema; persistência somente quando descrita na Ação. |
| Ação | **POST /sistema/reset** → SistemaController.reset() → SistemaService.reset(adminId, senha). O controller passa o id do administrador do JWT (requisicao.usuario.sub) e a senha informada. Antes do controller, o ValidationPipe valida o DTO: senha deve ser texto ("Informe a senha do administrador") e confirmacao deve ser igual a RESET ("Digite RESET para confirmar"). Em reset(), confirmarSenhaAdmin() busca o administrador com senha_hash e compara a senha com bcrypt; sem senha cadastrada responde 400 "Defina uma senha na sua conta para resetar o sistema" e senha incorreta responde 400 "Senha incorreta". Só então executa deleteMany em usuarios com tipo diferente de ADMIN_SISTEMA, todas as organizacoes, comissoes, reunioes, anexos.files, anexos.chunks, contadores e notificacoes. As exclusões usam Promise.all e não uma transação. A palavra RESET e a senha são validadas pela API, não apenas pela interface. |
| Pré-condição | Administrador autenticado, com senha cadastrada; na tela, digitar RESET e a própria senha (o botão Apagar tudo só habilita com os dois preenchidos). Tipo ADMIN_SISTEMA. |
| Pós-condição | Coleções listadas esvaziadas; administradores do sistema preservados. |
| Efeitos colaterais | Irreversível sem backup. A coleção notificacoes passou a ser esvaziada nesta revisão, pois o reset anterior deixava avisos órfãos. Os administradores do sistema são preservados. |

#### SD-SIS-03

[Implementação de SistemaService.reset()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.service.ts#L122). Operações auxiliares chamadas pelo método: `confirmarSenhaAdmin()`. O DTO está em [resetar-sistema.dto.ts](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/dto/resetar-sistema.dto.ts).

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as SistemaController
    participant S as SistemaService
    Note over U,T: Reinicializar dados do sistema
    T->>T: api("/sistema/reset", "POST", corpo)
    Note over T,C: HTTP POST /sistema/reset, autenticação e DTO antes do controller
    T->>C: reset(requisicao, dto)
    C->>S: reset(adminId, senha)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: confirmarSenhaAdmin(adminId, senha)
    Note over S: Em seguida, deleteMany nas coleções descritas na Ação de RF-SIS-03
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-SIS-04 — Criar dados de demonstração

| Campo | Especificação |
| --- | --- |
| Função | Criar dados de demonstração |
| Descrição | status=dados_de_teste_criados e lista dos usuários por cenário, sem senha. Dados fictícios inseridos. |
| Entradas | Variáveis TEST_USERS_PASSWORD e nomes/e-mails TEST_USER_NO_ORG, TEST_USER_ORG e TEST_USER_COMMISSION. |
| Origem | Administrador do sistema. TelaSistema. |
| Saída | status=dados_de_teste_criados e usuarios [{nome, email, cenario}], sem senha. |
| Destino | TelaSistema; persistência somente quando descrita na Ação. |
| Ação | **POST /sistema/popular-teste** → SistemaController.popularDadosDeTeste() → SistemaService.popularDadosDeTeste(). obterConfiguracaoUsuariosTeste() exige as sete variáveis. Calcula hash bcrypt custo 10, cria três usuarios, uma organização APROVADA com administrador e membro e uma comissão com um RESPONSAVEL. Se faltar alguma variável, responde 400 "Configure as contas de teste no .env" seguido dos nomes ausentes. Utiliza create(), não upsert; repetição pode encontrar e-mail já cadastrado. |
| Pré-condição | Conta ativa, JWT válido e Conta com tipo ADMIN_SISTEMA. Tipo ADMIN_SISTEMA. |
| Pós-condição | Dados fictícios inseridos. |
| Efeitos colaterais | Não é operação idempotente; usar ambiente de teste. |

#### SD-SIS-04

[Implementação de SistemaService.popularDadosDeTeste()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.service.ts#L141). Operações auxiliares chamadas pelo método: `obterConfiguracaoUsuariosTeste()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as SistemaController
    participant S as SistemaService
    participant D0 as Model<OrganizacaoDocument> (organizacoes)
    participant D1 as Model<ComissaoDocument> (comissoes)
    Note over U,T: Criar dados de demonstração
    T->>T: api("/sistema/popular-teste", "POST", corpo)
    Note over T,C: HTTP POST /sistema/popular-teste, autenticação e DTO antes do controller
    T->>C: popularDadosDeTeste()
    C->>S: popularDadosDeTeste()
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: obterConfiguracaoUsuariosTeste()
    S->>D0: create(argumento1)
    D0-->>S: retorno da operação
    S->>D1: create(argumento2)
    D1-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-SIS-05 — Consultar informações do sistema

| Campo | Especificação |
| --- | --- |
| Função | Consultar informações do sistema |
| Descrição | Versão da API, ambiente, tecnologias com versões e dados do servidor. Informações exibidas. |
| Entradas | Nenhuma entrada de negócio. |
| Origem | Administrador do sistema. TelaSistema. |
| Saída | sistema {nome, versao_api, ambiente, iniciada_em, fuso_horario}, tecnologias [{nome, versao, uso}] e servidor {sistema_operacional, arquitetura, cpu_modelo, nucleos, memoria_total_mb}. |
| Destino | TelaSistema; persistência somente quando descrita na Ação. |
| Ação | **GET /sistema/sobre** → SistemaController.sobre() → SistemaService.sobre(). Lê o package.json da API (versão do sistema e das bibliotecas, sem os prefixos ^ e ~), process.versions.node, os.type(), os.release(), os.arch() e os.cpus(), e consulta o comando buildInfo do MongoDB em versaoMongo(); se a consulta falha, a versão do MongoDB fica vazia. Lista Node.js, TypeScript, NestJS, MongoDB, Mongoose, bcrypt e class-validator. A tela complementa com as tecnologias do aplicativo, lidas do package.json do frontend (TypeScript, Expo SDK, React Native, React, Expo Router e React Hook Form). Os valores não mudam enquanto a API está em execução. |
| Pré-condição | Conta ativa, JWT válido e Conta com tipo ADMIN_SISTEMA. Tipo ADMIN_SISTEMA. |
| Pós-condição | Informações exibidas. |
| Efeitos colaterais | Nenhuma alteração. |

#### SD-SIS-05

[Implementação de SistemaService.sobre()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.service.ts#L37). Operações auxiliares chamadas pelo método: `versaoMongo()`.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as SistemaController
    participant S as SistemaService
    Note over U,T: Consultar informações do sistema
    T->>T: api("/sistema/sobre", "GET", corpo)
    Note over T,C: HTTP GET /sistema/sobre, autenticação e DTO antes do controller
    T->>C: sobre()
    C->>S: sobre()
    Note over S: Leitura do package.json, do sistema operacional e do MongoDB, detalhada no campo Ação de RF-SIS-05
    S->>S: versaoMongo()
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
    class SistemaController {
        +status()
        +sobre()
        +relatorios()
        +reset()
        +popularDadosDeTeste()
    }
    class SistemaService {
        +status()
        +sobre()
        +relatorios()
        +reset(adminId, senha)
        +popularDadosDeTeste()
    }
    class ResetarSistemaDto {
        +string senha
        +string confirmacao
    }
    class Usuario {
        +string nome
        +string email
        +string senha_hash
        +TipoUsuario tipo
        +TemaUsuario tema
        +string reset_senha_token_hash
        +Date reset_senha_expira_em
        +string reset_senha_codigo_hash
        +string verificacao_email_codigo_hash
        +Date verificacao_email_expira_em
        +string email_pendente
        +string email_pendente_codigo_hash
        +Date email_pendente_expira_em
        +boolean email_verificado
        +boolean ativo
        +string google_id
    }
    SistemaController ..> SistemaService : delega
    SistemaController ..> ResetarSistemaDto : valida o corpo do reset
    SistemaService ..> Usuario : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [SistemaController](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.controller.ts#L10) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [SistemaService](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.service.ts#L27) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `status()`, `sobre()`, `relatorios()`, `reset(adminId, senha)`, `popularDadosDeTeste()` |
| [ResetarSistemaDto](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/dto/resetar-sistema.dto.ts) | Valida o corpo de `POST /sistema/reset`: `senha` (texto) e `confirmacao` (igual a RESET). |

[Usuario](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/schemas/usuario.schema.ts#L23): Conta de acesso e preferências pessoais; não representa um vínculo com uma organização. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Usuario](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `GET /sistema/status` | [SistemaController.status()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.controller.ts#L14) → SistemaService.status() | @UseGuards(JwtAuthGuard, AdminSistemaGuard) |
| `GET /sistema/sobre` | [SistemaController.sobre()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.controller.ts#L19) → SistemaService.sobre() | @UseGuards(JwtAuthGuard, AdminSistemaGuard) |
| `GET /sistema/relatorios` | [SistemaController.relatorios()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.controller.ts#L24) → SistemaService.relatorios() | @UseGuards(JwtAuthGuard, AdminSistemaGuard) |
| `POST /sistema/reset` | [SistemaController.reset()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.controller.ts#L29) → SistemaService.reset(adminId, senha) | @UseGuards(JwtAuthGuard, AdminSistemaGuard); corpo validado por ResetarSistemaDto |
| `POST /sistema/popular-teste` | [SistemaController.popularDadosDeTeste()](https://github.com/Conecta-IFSP/BACKEND/blob/23ab910/src/sistema/sistema.controller.ts#L34) → SistemaService.popularDadosDeTeste() | @UseGuards(JwtAuthGuard, AdminSistemaGuard) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.

<details>
<summary>Argumentos utilizados nesta sequência</summary>

Os nomes abaixo abreviam expressões literais do método para manter o diagrama legível. Não são parâmetros adicionais da API. Encadeamentos de consulta como select(), populate(), sort(), lean() e exec() permanecem no método vinculado; filtros e ordenação estão descritos na Ação.

```typescript
const argumento1 = {
      nome: 'Organização de Teste',
      cidade: 'São Paulo',
      descricao: 'Criada para testes.',
      criada_por: membroOrganizacao._id,
      status: StatusOrganizacao.APROVADA,
      membros: [
        {
          usuario_id: membroOrganizacao._id,
          papel: PapelOrganizacao.ADMIN,
          status: StatusMembroOrganizacao.APROVADO,
          solicitado_em: new Date(),
          aprovado_em: new Date(),
        },
        {
          usuario_id: membroComissao._id,
          papel: PapelOrganizacao.MEMBRO,
          status: StatusMembroOrganizacao.APROVADO,
          solicitado_em: new Date(),
          aprovado_em: new Date(),
        },
      ],
    };

const argumento2 = {
      nome: 'Comissão de Teste',
      descricao: 'Criada para testes.',
      organizacao_id: organizacao._id,
      membros: [
        {
          usuario_id: membroComissao._id,
          papel: PapelComissao.RESPONSAVEL,
          adicionado_em: new Date(),
        },
      ],
    };
```

</details>
