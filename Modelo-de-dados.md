# Modelo de dados e dicionários

[Início](Home)

## Persistência física e representação relacional

O banco é MongoDB. As coleções principais são usuarios, organizacoes, comissoes, reunioes, notificacoes e contadores; anexos usam GridFS. Os nomes em maiúsculas no diagrama relacional representam relações lógicas para explicitar chaves e cardinalidades, não tabelas SQL efetivamente criadas. Membro, participante, presença, ata, avaliação e voto são subdocumentos. Não há foreign key SQL, cascade automático ou transação global implícita.

## Identificadores e valores iniciais

ObjectId ocupa 12 bytes, exibidos como24 hexadecimais:4 bytes de instante em segundos,5 bytes aleatórios associados ao processo e 3 bytes de contador iniciado aleatoriamente. O contador avança por objeto no processo; não é uma sequência de negócio iniciada em 1. Mongoose/driver gera o _id ao criar o documento; Votacao usa new Types.ObjectId() explicitamente. Não há valor inicial único nem incremento numérico global do _id. [Especificação BSON ObjectId](https://github.com/mongodb/specifications/blob/master/source/bson-objectid/objectid.md).

Contador é exceção: _id é a string atas:comissaoId:ano. $inc valor:1 com upsert produz o primeiro número1, e depois2,3… por comissão/ano. Ata.versao começa em 1 no primeiro rascunho e avança a cada salvamento/refação. presencas_revisao começa em 0 e aumenta em 1 por alteração de presença. Opção de voto começa em 0. Vínculos e avaliações com _id:false não recebem identificador próprio; sua chave lógica é composta pelo pai e pelo usuario_id. Anexo._id reutiliza o identificador de anexos.files.

Os tipos abaixo distinguem declaração TypeScript e restrições do @Prop. Referências Types.ObjectId não significam chave estrangeira validada pelo MongoDB. Há compatibilidade explícita com strings legadas no relatório e nas notificações; a uniformidade de todos os documentos antigos não foi comprovada nesta revisão.

## Diagrama de classes do domínio

```mermaid
classDiagram
 Usuario "1" <-- "0..*" MembroOrganizacao : usuario_id
 Organizacao "1" *-- "0..*" MembroOrganizacao : membros
 Organizacao "1" <-- "0..*" Comissao : organizacao_id
 Comissao "1" *-- "1..*" MembroComissao : membros
 Usuario "1" <-- "0..*" MembroComissao : usuario_id
 Comissao "1" <-- "0..*" Reuniao : comissao_id
 Reuniao "1" *-- "1..*" Participante : participantes
 Usuario "1" <-- "0..*" Participante : usuario_id
 Participante "1" *-- "0..1" Presenca : presenca
 Reuniao "1" *-- "0..*" Anexo : anexos
 Reuniao "1" *-- "0..*" Ata : vigente_e_historico
 Ata "1" *-- "0..*" AvaliacaoAta : avaliacoes
 Usuario "1" <-- "0..*" AvaliacaoAta : usuario_id
 Reuniao "1" *-- "0..*" Votacao : votacoes
 Votacao "1" *-- "0..*" Voto : votos
 Usuario "1" <-- "0..*" Voto : usuario_id
 Usuario "1" <-- "0..*" Notificacao : destinatario
```

As multiplicidades representam registros íntegros produzidos pelos fluxos normais; referências órfãs e dados legados não são eliminados automaticamente. Ata vigente é0..1 e atas_canceladas é0..N; o diagrama agrega ambas como0..N. Aprovadores é uma lista de referências a Usuario, não uma lista de AvaliacaoAta.

## Diagrama relacional lógico

```mermaid
erDiagram
 USUARIO {
  ObjectId _id PK
  string nome
  string email
  string senha_hash
  string tipo
  string tema
  string reset_senha_token_hash
  date reset_senha_expira_em
  string reset_senha_codigo_hash
  string verificacao_email_codigo_hash
  date verificacao_email_expira_em
  string email_pendente
  string email_pendente_codigo_hash
  date email_pendente_expira_em
  boolean email_verificado
  boolean ativo
  string google_id
  string provedor_autenticacao
  string avatar_url
  date criado_em
  date atualizado_em
 }
 ORGANIZACAO {
  ObjectId _id PK
  string nome
  string cidade
  string descricao
  string status
  ObjectId criada_por FK
  string codigo_acesso
  date criado_em
  date atualizado_em
 }
 ORGANIZACAO_MEMBRO {
  ObjectId organizacao_id PK
  ObjectId usuario_id PK
  string papel
  string status
  date solicitado_em
  date aprovado_em
 }
 COMISSAO {
  ObjectId _id PK
  string nome
  string descricao
  ObjectId organizacao_id FK
  boolean ativo
  date criado_em
  date atualizado_em
 }
 COMISSAO_MEMBRO {
  ObjectId comissao_id PK
  ObjectId usuario_id PK
  string papel
  date adicionado_em
 }
 REUNIAO {
  ObjectId _id PK
  number presencas_revisao
  ObjectId comissao_id FK
  string titulo
  string local
  date inicio
  date fim
  boolean dia_inteiro
  date horario_alterado_em
  string pauta
  ObjectId criada_por FK
  string situacao
  date criado_em
  date atualizado_em
 }
 PARTICIPANTE {
  ObjectId reuniao_id PK
  ObjectId usuario_id PK
  string convite
 }
 PRESENCA {
  ObjectId reuniao_id PK
  ObjectId usuario_id PK
  date entrada
  date saida
  string situacao
  string marcada_por
 }
 ATA {
  ObjectId reuniao_id PK
  int versao PK
  string conteudo
  string situacao
  ObjectId autor_id FK
  date atualizada_em
  date enviada_em
  date prazo
  number numero
  number ano
  date aprovada_em
  date cancelada_em
 }
 ATA_AVALIACAO {
  ObjectId reuniao_id PK
  int versao PK
  ObjectId usuario_id PK
  string decisao
  string trecho
  string justificativa
  date em
 }
 VOTACAO {
  ObjectId _id PK
  string titulo
  string descricao
  string situacao
  ObjectId aberta_por
  date aberta_em
  date encerrada_em
 }
 VOTO {
  ObjectId votacao_id PK
  ObjectId usuario_id PK
  number opcao
  date votado_em
 }
 ANEXO {
  ObjectId _id PK
  string nome
  string tipo
  number tamanho
  date enviado_em
 }
 NOTIFICACAO {
  ObjectId _id PK
  objectid usuario_id FK
  string chave
  string titulo
  string mensagem
  string destino
  string tipo
  date lida_em
  date expira_em
  date criada_em
  date atualizada_em
 }
 CONTADOR {
  string _id PK
  number valor
 }
 ATA_APROVADOR {
 ObjectId reuniao_id PK, FK
 int versao PK, FK
 ObjectId usuario_id PK, FK
 }
 VOTACAO_OPCAO {
 ObjectId votacao_id PK, FK
 int indice PK
 string texto
 }
 USUARIO ||--o{ ORGANIZACAO_MEMBRO : participa
 ORGANIZACAO ||--o{ ORGANIZACAO_MEMBRO : contem
 ORGANIZACAO ||--o{ COMISSAO : possui
 COMISSAO ||--|{ COMISSAO_MEMBRO : contem
 USUARIO ||--o{ COMISSAO_MEMBRO : integra
 COMISSAO ||--o{ REUNIAO : agenda
 REUNIAO ||--|{ PARTICIPANTE : convida
 USUARIO ||--o{ PARTICIPANTE : participa
 PARTICIPANTE ||--o| PRESENCA : registra
 REUNIAO ||--o{ ATA : historico
 ATA ||--o{ ATA_APROVADOR : seleciona
 USUARIO ||--o{ ATA_APROVADOR : aprova
 ATA_APROVADOR ||--o| ATA_AVALIACAO : decide
 REUNIAO ||--o{ VOTACAO : contem
 VOTACAO ||--|{ VOTACAO_OPCAO : oferece
 VOTACAO ||--o{ VOTO : recebe
 USUARIO ||--o{ VOTO : registra
 REUNIAO ||--o{ ANEXO : contem
 USUARIO ||--o{ NOTIFICACAO : recebe
```

No diagrama, ObjectId indica o tipo lógico da referência. O tipo efetivamente configurado, inclusive campos Mixed e arrays, está detalhado abaixo. Campos de associação que vêm do documento pai são chaves do modelo lógico, não atributos duplicados no subdocumento físico.

## Dicionário das relações lógicas

| Relação | Chave lógica / referência | Armazenamento real e restrição |
| --- | --- | --- |
| USUARIO | PK _id | usuarios; email único; google_id único esparso. |
| ORGANIZACAO | PK _id; criada_por→USUARIO | organizacoes; codigo_acesso único; nome é conferido pelo serviço, sem índice único de nome. |
| ORGANIZACAO_MEMBRO | PK (organizacao_id, usuario_id); referências aos dois pais | organizacoes.membros[]; sem _id próprio; autorização por papel e status. |
| COMISSAO | PK _id; organizacao_id→ORGANIZACAO | comissoes; desativação por ativo=false. |
| COMISSAO_MEMBRO | PK (comissao_id, usuario_id) | comissoes.membros[]; schema valida usuário único e um RESPONSAVEL; operações externas que removem vínculos precisam de regularização. |
| REUNIAO | PK _id; comissao_id→COMISSAO; criada_por→USUARIO | reunioes; índices (comissao_id, inicio) e(participantes.usuario_id, inicio). |
| PARTICIPANTE | PK (reuniao_id, usuario_id) | reunioes.participantes[]; convite e presença do mesmo usuário. |
| PRESENCA | PK/FK (reuniao_id, usuario_id) | participantes[].presenca; não existe coleção separada. |
| ATA | PK lógica (reuniao_id, versao); autor_id→USUARIO | reunioes.ata e atas_canceladas[]; versão identifica revisão, não ObjectId separado. |
| ATA_APROVADOR | PK (reuniao_id, versao, usuario_id); FK para ATA e USUARIO | Cada ObjectId em ata.aprovadores é uma linha lógica. Selecionado na publicação a partir das presenças CONFIRMADA; não possui status próprio nem incremento. |
| ATA_AVALIACAO | PK/FK (reuniao_id, versao, usuario_id)→ATA_APROVADOR | ata.avaliacoes[]: decisao, trecho?, justificativa?, em; decisão única pelo serviço, não índice SQL. |
| VOTACAO | PK _id; FK reuniao_id | reunioes.votacoes[]; ObjectId próprio. |
| VOTACAO_OPCAO | PK (votacao_id, indice) | votacoes[].opcoes[indice]; índice começa 0;2–10 textos distintos. |
| VOTO | PK (votacao_id, usuario_id); FK (votacao_id, opcao)→VOTACAO_OPCAO | votacoes[].votos[]; concorrência protegida pelo filtro de atualização; sem _id. |
| ANEXO | PK _id; FK reuniao_id e arquivos GridFS | reunioes.anexos[]; conteúdo separado em anexos.files/chunks. |
| NOTIFICACAO | PK _id; usuario_id→USUARIO; UNIQUE(usuario_id, chave) | notificacoes; expira_em filtra consulta, sem TTL automático declarado. |
| CONTADOR | PK _id textual | contadores; valor numérico incrementado atomicamente por série. |

## Usuario

Conta de acesso e preferências pessoais; não representa um vínculo com uma organização. [Usuario](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/schemas/usuario.schema.ts#L23). Coleção: `usuarios`.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| nome | string | @Prop({ required: true, trim: true, }) | Nome de apresentação. |
| email | string | @Prop({ required: true, unique: true, lowercase: true, trim: true, }) | Endereço usado para identificar a conta ou contato. |
| senha_hash | string | @Prop({ required: false, select: false, }) | Hash bcrypt da senha local; não contém a senha em texto. |
| tipo | TipoUsuario | @Prop({ type: String, enum: TipoUsuario, default: TipoUsuario.USUARIO, }) | Categoria da conta ou do aviso; valores do schema/serviço. |
| tema | TemaUsuario | @Prop({ type: String, enum: TemaUsuario, default: TemaUsuario.SISTEMA, }) | Preferência visual claro, escuro ou sistema. |
| reset_senha_token_hash | string | @Prop({ select: false }) | Hash SHA-256 do segredo temporário indicado pelo nome; não é o código original. |
| reset_senha_expira_em | Date | @Prop({ select: false }) | Limite de validade do código/token desse fluxo. |
| reset_senha_codigo_hash | string | @Prop({ select: false }) | Hash SHA-256 do segredo temporário indicado pelo nome; não é o código original. |
| verificacao_email_codigo_hash | string | @Prop({ select: false }) | Hash SHA-256 do segredo temporário indicado pelo nome; não é o código original. |
| verificacao_email_expira_em | Date | @Prop({ select: false }) | Limite de validade do código/token desse fluxo. |
| email_pendente | string | @Prop({ select: false }) | Novo endereço aguardando código de confirmação. |
| email_pendente_codigo_hash | string | @Prop({ select: false }) | Hash SHA-256 do segredo temporário indicado pelo nome; não é o código original. |
| email_pendente_expira_em | Date | @Prop({ select: false }) | Limite de validade do código/token desse fluxo. |
| email_verificado | boolean | @Prop({ default: true }) | Indica conclusão da confirmação de e-mail. |
| ativo | boolean | @Prop({ default: true, }) | Disponibilidade lógica do registro. |
| google_id | string | @Prop({ select: false, sparse: true, unique: true }) | Identificador sub fornecido pelo Google. |
| provedor_autenticacao | ProvedorAutenticacao | @Prop({ type: String, enum: ProvedorAutenticacao, default: ProvedorAutenticacao.LOCAL, }) | Origem do acesso: LOCAL, GOOGLE ou AMBOS. |
| avatar_url | string | @Prop({ select: false }) | Endereço da imagem de perfil retornada pelo Google. |

O schema inclui `_id: ObjectId` gerado automaticamente. Timestamps: criado_em e atualizado_em. Mongoose mantém __v como versionKey padrão; isso não substitui o controle de concorrência dos serviços.

### Tipos efetivos do schema Usuario

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| nome | String | Sim | Sem default declarado | — | Seleção padrão |
| email | String | Sim | Sem default declarado | — | Seleção padrão |
| senha_hash | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| tipo | String | Não | "USUARIO" | ADMIN_SISTEMA, USUARIO | Seleção padrão |
| tema | String | Não | "sistema" | sistema, escuro, claro | Seleção padrão |
| reset_senha_token_hash | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| reset_senha_expira_em | Date | Não | Sem default declarado | — | Excluído da seleção padrão |
| reset_senha_codigo_hash | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| verificacao_email_codigo_hash | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| verificacao_email_expira_em | Date | Não | Sem default declarado | — | Excluído da seleção padrão |
| email_pendente | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| email_pendente_codigo_hash | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| email_pendente_expira_em | Date | Não | Sem default declarado | — | Excluído da seleção padrão |
| email_verificado | Boolean | Não | true | — | Seleção padrão |
| ativo | Boolean | Não | true | — | Seleção padrão |
| google_id | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| provedor_autenticacao | String | Não | "LOCAL" | AMBOS, GOOGLE, LOCAL | Seleção padrão |
| avatar_url | String | Não | Sem default declarado | — | Excluído da seleção padrão |
| _id | ObjectId | Não | "função" | — | Seleção padrão |
| criado_em | Date | Não | Sem default declarado | — | Seleção padrão |
| atualizado_em | Date | Não | Sem default declarado | — | Seleção padrão |

## Organizacao

Instituição cadastrada, autorização global e equipe com vínculos próprios. [Organizacao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/schemas/organizacao.schema.ts#L69). Coleção: `organizacoes`.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| nome | string | @Prop({ required: true, trim: true, }) | Nome de apresentação. |
| cidade | string | @Prop({ required: true, trim: true, }) | Cidade da organização. |
| descricao | string | @Prop() | Texto explicativo complementar. |
| status | StatusOrganizacao | @Prop({ type: String, enum: StatusOrganizacao, default: StatusOrganizacao.PENDENTE, }) | Situação de autorização do registro ou vínculo. |
| criada_por | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true, }) | Referência ao usuário que cadastrou o registro. |
| codigo_acesso | string | @Prop({ required: true, unique: true, select: false, default: gerarCodigoAcesso, }) | Código de dez caracteres para solicitar vínculo na organização. |
| membros | MembroOrganizacao[] | @Prop({ type: [MembroOrganizacaoSchema], default: [], }) | Lista de vínculos embutidos; cada vínculo aponta para um usuário. |

O schema inclui `_id: ObjectId` gerado automaticamente. Timestamps: criado_em e atualizado_em. Mongoose mantém __v como versionKey padrão; isso não substitui o controle de concorrência dos serviços.

### Tipos efetivos do schema Organizacao

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| nome | String | Sim | Sem default declarado | — | Seleção padrão |
| cidade | String | Sim | Sem default declarado | — | Seleção padrão |
| descricao | String | Não | Sem default declarado | — | Seleção padrão |
| status | String | Não | "PENDENTE" | REVOGADA, APROVADA, PENDENTE | Seleção padrão |
| criada_por | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| codigo_acesso | String | Sim | "função" | — | Excluído da seleção padrão |
| membros | Array | Não | "função" | — | Seleção padrão |
| _id | ObjectId | Não | "função" | — | Seleção padrão |
| criado_em | Date | Não | Sem default declarado | — | Seleção padrão |
| atualizado_em | Date | Não | Sem default declarado | — | Seleção padrão |

## MembroOrganizacao

Vínculo embutido entre usuário e organização, com papel e situação de acesso. [MembroOrganizacao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/organizacoes/schemas/organizacao.schema.ts#L36). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| usuario_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true, }) | Referência ao usuário associado a este vínculo, decisão, voto ou aviso. |
| papel | PapelOrganizacao | @Prop({ type: String, enum: PapelOrganizacao, required: true, }) | Permissão exercida no vínculo. |
| status | StatusMembroOrganizacao | @Prop({ type: String, enum: StatusMembroOrganizacao, default: StatusMembroOrganizacao.PENDENTE, }) | Situação de autorização do registro ou vínculo. |
| solicitado_em | Date | @Prop({ default: Date.now }) | Instante em que o vínculo foi solicitado/convidado. |
| aprovado_em | Date | @Prop() | Instante da aprovação do vínculo. |

### Tipos efetivos do schema MembroOrganizacao

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| usuario_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| papel | String | Sim | Sem default declarado | MEMBRO, ADMIN | Seleção padrão |
| status | String | Não | "PENDENTE" | CONVIDADO, REJEITADO, APROVADO, PENDENTE | Seleção padrão |
| solicitado_em | Date | Não | "função" | — | Seleção padrão |
| aprovado_em | Date | Não | Sem default declarado | — | Seleção padrão |

## Comissao

Grupo de trabalho de uma organização, com estado ativo e equipe. [Comissao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/schemas/comissao.schema.ts#L36). Coleção: `comissoes`.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| nome | string | @Prop({ required: true, trim: true, }) | Nome de apresentação. |
| descricao | string | @Prop() | Texto explicativo complementar. |
| organizacao_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Organizacao', required: true, }) | Referência à organização proprietária da comissão. |
| membros | MembroComissao[] | @Prop({ type: [MembroComissaoSchema], default: [], validate: { validator: (membros: MembroComissao[]) => membros.filter((m) => m.papel === PapelComissao.RESPONSAVEL).length === 1 && new Set(membros.map((m) => m.usuario_id.toString())).size === membros.length, message: 'A comissão deve ter exatamente um responsável e integrantes únicos', }, }) | Lista de vínculos embutidos; cada vínculo aponta para um usuário. |
| ativo | boolean | @Prop({ default: true, }) | Disponibilidade lógica do registro. |

O schema inclui `_id: ObjectId` gerado automaticamente. Timestamps: criado_em e atualizado_em. versionKey:false; sem __v.

### Tipos efetivos do schema Comissao

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| nome | String | Sim | Sem default declarado | — | Seleção padrão |
| descricao | String | Não | Sem default declarado | — | Seleção padrão |
| organizacao_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| membros | Array | Não | "função" | — | Seleção padrão |
| ativo | Boolean | Não | true | — | Seleção padrão |
| _id | ObjectId | Não | "função" | — | Seleção padrão |
| criado_em | Date | Não | Sem default declarado | — | Seleção padrão |
| atualizado_em | Date | Não | Sem default declarado | — | Seleção padrão |

## MembroComissao

Participação embutida na equipe da comissão; exatamente um vínculo deve ser RESPONSAVEL nos fluxos de comissão. [MembroComissao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/comissoes/schemas/comissao.schema.ts#L11). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| usuario_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true, }) | Referência ao usuário associado a este vínculo, decisão, voto ou aviso. |
| papel | PapelComissao | @Prop({ type: String, enum: PapelComissao, required: true, }) | Permissão exercida no vínculo. |
| adicionado_em | Date | @Prop({ default: Date.now, }) | Instante de inclusão na comissão. |

### Tipos efetivos do schema MembroComissao

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| usuario_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| papel | String | Sim | Sem default declarado | MEMBRO, RESPONSAVEL | Seleção padrão |
| adicionado_em | Date | Não | "função" | — | Seleção padrão |

## Reuniao

Agendamento e agregado de participantes, anexos, presenças, atas e votações. [Reuniao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L226). Coleção: `reunioes`.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| presencas_revisao | number | @Prop({ default: 0 }) | Revisão incrementada em alterações de presença; comparada na escrita da ata. |
| acesso_presenca | { hash: string; inicio: Date; fim: Date; responsavel_id: string; criado_em: Date } | @Prop({ type: Object, select: false }) | Objeto de controle do link; hash e validade, oculto nas consultas usuais. |
| historico_presencas | Record<string, unknown>[] | @Prop({ type: [Object], default: [], select: false }) | Registros de correções de presença; selecionados apenas na consulta autorizada. |
| ata | Ata | @Prop({ type: AtaSchema }) | Ata vigente embutida na reunião. |
| votacoes | Votacao[] | @Prop({ type: [VotacaoSchema], default: [] }) | Votações embutidas na reunião. |
| atas_canceladas | Ata[] | @Prop({ type: [AtaSchema], default: [] }) | Histórico de versões reprovadas substituídas e marcadas CANCELADA. |
| comissao_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Comissao', required: true, }) | Referência à comissão da reunião. |
| titulo | string | @Prop({ required: true, trim: true, }) | Título apresentado ao usuário. |
| local | string | @Prop({ type: String, default: '', trim: true, }) | Local da reunião; string vazia quando não informado. |
| inicio | Date | @Prop({ required: true }) | Instante de início previsto. |
| fim | Date | @Prop({ required: true }) | Instante de término previsto. |
| dia_inteiro | boolean | @Prop({ type: Boolean, default: false }) | Indica apresentação como reunião de dia inteiro. |
| horario_alterado_em | Date | @Prop() | Instante da mudança de horário que solicita reconfirmação dos convidados. |
| anexos | Anexo[] | @Prop({ type: [AnexoSchema], default: [] }) | Lista de metadados de arquivos da reunião. |
| pauta | string | @Prop({ type: String, default: '', trim: true, }) | Assuntos previstos para a reunião. |
| criada_por | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true, }) | Referência ao usuário que cadastrou o registro. |
| situacao | SituacaoReuniao | @Prop({ type: String, enum: SituacaoReuniao, default: SituacaoReuniao.AGENDADA, }) | Estado do processo; valores específicos indicados pelo enum. |
| participantes | Participante[] | @Prop({ type: [ParticipanteSchema], default: [], }) | Convites e presenças dos usuários da reunião. |

O schema inclui `_id: ObjectId` gerado automaticamente. Timestamps: criado_em e atualizado_em. versionKey:false; sem __v.

### Tipos efetivos do schema Reuniao

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| presencas_revisao | Number | Não | 0 | — | Seleção padrão |
| acesso_presenca | Mixed | Não | Sem default declarado | — | Excluído da seleção padrão |
| historico_presencas | Array | Não | "função" | — | Excluído da seleção padrão |
| ata | Embedded | Não | Sem default declarado | — | Seleção padrão |
| votacoes | Array | Não | "função" | — | Seleção padrão |
| atas_canceladas | Array | Não | "função" | — | Seleção padrão |
| comissao_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| titulo | String | Sim | Sem default declarado | — | Seleção padrão |
| local | String | Não | "" | — | Seleção padrão |
| inicio | Date | Sim | Sem default declarado | — | Seleção padrão |
| fim | Date | Sim | Sem default declarado | — | Seleção padrão |
| dia_inteiro | Boolean | Não | false | — | Seleção padrão |
| horario_alterado_em | Date | Não | Sem default declarado | — | Seleção padrão |
| anexos | Array | Não | "função" | — | Seleção padrão |
| pauta | String | Não | "" | — | Seleção padrão |
| criada_por | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| situacao | String | Não | "AGENDADA" | CANCELADA, AGENDADA | Seleção padrão |
| participantes | Array | Não | "função" | — | Seleção padrão |
| _id | ObjectId | Não | "função" | — | Seleção padrão |
| criado_em | Date | Não | Sem default declarado | — | Seleção padrão |
| atualizado_em | Date | Não | Sem default declarado | — | Seleção padrão |

## Participante

Convite e participação de um usuário em uma reunião. [Participante](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L59). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| usuario_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true, }) | Referência ao usuário associado a este vínculo, decisão, voto ou aviso. |
| convite | RespostaConvite | @Prop({ type: String, enum: RespostaConvite, default: RespostaConvite.PENDENTE, }) | Resposta ao convite: PENDENTE, ACEITO ou RECUSADO. |
| presenca | Presenca | @Prop({ type: PresencaSchema }) | Registro opcional de entrada/saída do participante. |

### Tipos efetivos do schema Participante

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| usuario_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| convite | String | Não | "PENDENTE" | RECUSADO, ACEITO, PENDENTE | Seleção padrão |
| presenca | Embedded | Não | Sem default declarado | — | Seleção padrão |

## Presenca

Instantes de entrada/saída e validação da participação. [Presenca](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L34). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| entrada | Date | @Prop({ required: true }) | Instante registrado da entrada. |
| saida | Date | @Prop() | Instante da saída; ausente enquanto não registrado. |
| situacao | SituacaoPresenca | @Prop({ type: String, enum: SituacaoPresenca, required: true, }) | Estado do processo; valores específicos indicados pelo enum. |
| marcada_por | OrigemPresenca | @Prop({ type: String, enum: OrigemPresenca, required: true, }) | Origem do registro: PROPRIO, RESPONSAVEL ou LINK. |

### Tipos efetivos do schema Presenca

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| entrada | Date | Sim | Sem default declarado | — | Seleção padrão |
| saida | Date | Não | Sem default declarado | — | Seleção padrão |
| situacao | String | Sim | Sem default declarado | RECUSADA, CONFIRMADA, AGUARDANDO | Seleção padrão |
| marcada_por | String | Sim | Sem default declarado | RESPONSAVEL, PROPRIO, LINK | Seleção padrão |

## Ata

Texto versionado da reunião e seu processo de aprovação. [Ata](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L114). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| conteudo | string | @Prop({ required: true, minlength: 20, maxlength: 20000 }) | Texto integral da ata. |
| versao | number | @Prop({ required: true, min: 1 }) | Contador de revisão usado para impedir sobrescrita concorrente. |
| situacao | SituacaoAta | @Prop({ type: String, required: true, enum: SituacaoAta }) | Estado do processo; valores específicos indicados pelo enum. |
| autor_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true }) | Referência ao usuário responsável pela redação da versão. |
| atualizada_em | Date | @Prop({ required: true }) | Instante da última atualização da ata ou notificação. |
| enviada_em | Date | @Prop() | Instante de envio da ata para aprovação. |
| prazo | Date | @Prop() | Data informativa de resposta escolhida no envio da ata. |
| aprovadores | Types.ObjectId[] | @Prop({ type: [Types.ObjectId], default: [] }) | IDs dos participantes com presença confirmada no momento da publicação. |
| avaliacoes | AvaliacaoAta[] | @Prop({ type: [AvaliacaoAtaSchema], default: [] }) | Decisões registradas pelos aprovadores. |
| numero | number | @Prop({ min: 1 }) | Número sequencial da ata aprovada dentro da comissão/ano. |
| ano | number | @Prop() | Ano da numeração em America/Sao_Paulo. |
| aprovada_em | Date | @Prop() | Instante em que todos os aprovadores aprovaram. |
| cancelada_em | Date | @Prop() | Instante em que a versão reprovada foi substituída. |

### Tipos efetivos do schema Ata

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| conteudo | String | Sim | Sem default declarado | — | Seleção padrão |
| versao | Number | Sim | Sem default declarado | — | Seleção padrão |
| situacao | String | Sim | Sem default declarado | CANCELADA, REPROVADA, APROVADA, EM_APROVACAO, RASCUNHO | Seleção padrão |
| autor_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| atualizada_em | Date | Sim | Sem default declarado | — | Seleção padrão |
| enviada_em | Date | Não | Sem default declarado | — | Seleção padrão |
| prazo | Date | Não | Sem default declarado | — | Seleção padrão |
| aprovadores | Array | Não | "função" | — | Seleção padrão |
| avaliacoes | Array | Não | "função" | — | Seleção padrão |
| numero | Number | Não | Sem default declarado | — | Seleção padrão |
| ano | Number | Não | Sem default declarado | — | Seleção padrão |
| aprovada_em | Date | Não | Sem default declarado | — | Seleção padrão |
| cancelada_em | Date | Não | Sem default declarado | — | Seleção padrão |

## AvaliacaoAta

Decisão individual de um aprovador para a versão da ata. [AvaliacaoAta](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L94). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| usuario_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true }) | Referência ao usuário associado a este vínculo, decisão, voto ou aviso. |
| decisao | DecisaoAta | @Prop({ type: String, enum: DecisaoAta, required: true }) | Aprovação ou reprovação da ata. |
| trecho | string | @Prop({ trim: true, maxlength: 20000 }) | Trecho opcional do conteúdo apontado na reprovação. |
| justificativa | string | @Prop({ trim: true, maxlength: 500 }) | Motivo opcional da reprovação. |
| em | Date | @Prop({ required: true }) | Instante de avaliação. |

### Tipos efetivos do schema AvaliacaoAta

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| usuario_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| decisao | String | Sim | Sem default declarado | REPROVADA, APROVADA | Seleção padrão |
| trecho | String | Não | Sem default declarado | — | Seleção padrão |
| justificativa | String | Não | Sem default declarado | — | Seleção padrão |
| em | Date | Sim | Sem default declarado | — | Seleção padrão |

## Votacao

Questão deliberativa com opções e votos embutidos na reunião. [Votacao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L172). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| _id | Types.ObjectId | Sem @Prop próprio; preenchido pelo schema/timestamps. | Identificador da entidade; regras de geração na seção Identificadores. |
| titulo | string | @Prop({ required: true, trim: true, minlength: 3, maxlength: 200 }) | Título apresentado ao usuário. |
| descricao | string | @Prop({ type: String, default: '', trim: true, maxlength: 1000 }) | Texto explicativo complementar. |
| opcoes | string[] | @Prop({ type: [String], required: true }) | Textos das alternativas; posição no array é o índice de voto. |
| situacao | SituacaoVotacao | @Prop({ type: String, enum: SituacaoVotacao, default: SituacaoVotacao.ABERTA, }) | Estado do processo; valores específicos indicados pelo enum. |
| aberta_por | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true }) | Referência ao responsável que abriu a votação. |
| aberta_em | Date | @Prop({ required: true }) | Instante de abertura. |
| encerrada_em | Date | @Prop() | Instante de encerramento manual; apresentação pode usar fim da reunião. |
| votos | Voto[] | @Prop({ type: [VotoSchema], default: [] }) | Votos individuais armazenados; omitidos da resposta pública da reunião. |

### Tipos efetivos do schema Votacao

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| titulo | String | Sim | Sem default declarado | — | Seleção padrão |
| descricao | String | Não | "" | — | Seleção padrão |
| opcoes | Array | Sim | "função" | — | Seleção padrão |
| situacao | String | Não | "ABERTA" | ENCERRADA, ABERTA | Seleção padrão |
| aberta_por | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| aberta_em | Date | Sim | Sem default declarado | — | Seleção padrão |
| encerrada_em | Date | Não | Sem default declarado | — | Seleção padrão |
| votos | Array | Não | "função" | — | Seleção padrão |
| _id | ObjectId | Não | "função" | — | Seleção padrão |

## Voto

Escolha individual por índice de opção, com usuário e instante. [Voto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L158). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| usuario_id | Types.ObjectId | @Prop({ type: Types.ObjectId, ref: 'Usuario', required: true }) | Referência ao usuário associado a este vínculo, decisão, voto ou aviso. |
| opcao | number | @Prop({ required: true, min: 0 }) | Índice da alternativa escolhida, iniciado em zero. |
| votado_em | Date | @Prop({ required: true }) | Instante de registro do voto. |

### Tipos efetivos do schema Voto

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| usuario_id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| opcao | Number | Sim | Sem default declarado | — | Seleção padrão |
| votado_em | Date | Sim | Sem default declarado | — | Seleção padrão |

## Anexo

Metadados de um arquivo cujo conteúdo está no GridFS. [Anexo](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/reuniao.schema.ts#L207). Subdocumento embutido; não possui coleção própria.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| _id | Types.ObjectId | @Prop({ type: Types.ObjectId, required: true }) | Identificador da entidade; regras de geração na seção Identificadores. |
| nome | string | @Prop({ required: true, trim: true, maxlength: 200 }) | Nome de apresentação. |
| tipo | string | @Prop({ required: true }) | Categoria da conta ou do aviso; valores do schema/serviço. |
| tamanho | number | @Prop({ required: true, min: 1 }) | Quantidade de bytes do arquivo. |
| enviado_em | Date | @Prop({ required: true }) | Instante de envio do arquivo. |

### Tipos efetivos do schema Anexo

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| _id | Mixed | Sim | Sem default declarado | — | Seleção padrão |
| nome | String | Sim | Sem default declarado | — | Seleção padrão |
| tipo | String | Sim | Sem default declarado | — | Seleção padrão |
| tamanho | Number | Sim | Sem default declarado | — | Seleção padrão |
| enviado_em | Date | Sim | Sem default declarado | — | Seleção padrão |

## Contador

Sequência de números de atas por comissão e ano. [Contador](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/reunioes/schemas/contador.schema.ts#L7). Coleção: `contadores`.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| _id | string | @Prop({ type: String, required: true }) | Identificador da entidade; regras de geração na seção Identificadores. |
| valor | number | @Prop({ required: true }) | Valor atual do contador; incrementado por 1 na alocação de número. |

### Tipos efetivos do schema Contador

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| _id | String | Sim | Sem default declarado | — | Seleção padrão |
| valor | Number | Sim | Sem default declarado | — | Seleção padrão |

## Notificacao

Aviso privado de um destinatário, com destino de navegação e controle de leitura. [Notificacao](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/notificacoes/notificacao.schema.ts#L4). Coleção: `notificacoes`.

| Atributo | Tipo declarado | Obrigatoriedade, padrão e restrições do schema | Significado |
| --- | --- | --- | --- |
| usuario_id | Types.ObjectId | @Prop({ type: SchemaTypes.ObjectId, required: true, index: true }) | Referência ao usuário associado a este vínculo, decisão, voto ou aviso. |
| chave | string | @Prop({ required: true }) | Identificador de deduplicação do aviso por destinatário. |
| titulo | string | @Prop({ required: true }) | Título apresentado ao usuário. |
| mensagem | string | @Prop({ required: true }) | Texto do aviso. |
| destino | string | @Prop({ required: true }) | Rota interna aberta ao selecionar a notificação. |
| tipo | string | @Prop({ required: true }) | Categoria da conta ou do aviso; valores do schema/serviço. |
| lida_em | Date | @Prop() | Primeira leitura; ausência significa não lida. |
| expira_em | Date | @Prop() | Limite de validade do aviso, quando definido. |
| criada_em | Date | Sem @Prop próprio; preenchido pelo schema/timestamps. | Instante de criação da notificação. |

O schema inclui `_id: ObjectId` gerado automaticamente. Timestamps: criada_em e atualizada_em. Mongoose mantém __v como versionKey padrão; isso não substitui o controle de concorrência dos serviços.

### Tipos efetivos do schema Notificacao

A tabela abaixo foi obtida de `Schema.paths` após compilar o backend. `Mixed` permite valores de tipos diferentes: a declaração TypeScript `Types.ObjectId` não impõe sozinha a conversão/validação de ObjectId no Mongoose. `Array` e `Embedded` remetem aos subdocumentos descritos acima. Valores de função default são expressões, não valores fixos já gravados.

| Campo | Tipo Mongoose | Required | Default | Enum | Seleção |
| --- | --- | --- | --- | --- | --- |
| usuario_id | ObjectId | Sim | Sem default declarado | — | Seleção padrão |
| chave | String | Sim | Sem default declarado | — | Seleção padrão |
| titulo | String | Sim | Sem default declarado | — | Seleção padrão |
| mensagem | String | Sim | Sem default declarado | — | Seleção padrão |
| destino | String | Sim | Sem default declarado | — | Seleção padrão |
| tipo | String | Sim | Sem default declarado | — | Seleção padrão |
| lida_em | Date | Não | Sem default declarado | — | Seleção padrão |
| expira_em | Date | Não | Sem default declarado | — | Seleção padrão |
| _id | ObjectId | Não | "função" | — | Seleção padrão |
| criada_em | Date | Não | Sem default declarado | — | Seleção padrão |
| atualizada_em | Date | Não | Sem default declarado | — | Seleção padrão |

## Objetos de acesso e auditoria

| Caminho | Tipo / criação | Significado e restrição |
| --- | --- | --- |
| reunioes.acesso_presenca.hash | string SHA-256 hexadecimal | Hash do código de 32 bytes; código original não é persistido. |
| reunioes.acesso_presenca.inicio / fim | Date | Cópia dos horários na emissão; alteração invalida o link. |
| reunioes.acesso_presenca.responsavel_id | string | ID do responsável emissor; comparado com responsável atual. |
| reunioes.acesso_presenca.criado_em | Date | Instante da emissão. |
| reunioes.historico_presencas[].participante_id | string | ID do participante corrigido. |
| reunioes.historico_presencas[].responsavel_id | string | ID de quem corrigiu. |
| reunioes.historico_presencas[].alterada_em | Date | Instante da correção. |
| reunioes.historico_presencas[].motivo | string5–500 | Justificativa obrigatória no DTO. |
| reunioes.historico_presencas[].antes / depois | objeto Presenca; antes pode ser null | Valores anteriores e novos; campos tipados genericamente como Record no schema. |
| anexos.files | GridFS metadata: _id, length, chunkSize, uploadDate, filename, metadata | Arquivo físico; conteúdo dividido em chunks. |
| anexos.chunks | _id:ObjectId, files_id:ObjectId, n:int, data:binário | files_id referencia arquivo;n começa 0 e aumenta1 por bloco, com índice composto único do GridFS. |
