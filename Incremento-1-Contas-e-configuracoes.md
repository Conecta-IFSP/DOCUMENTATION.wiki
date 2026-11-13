# Incremento 1 — Contas e configurações

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de contas e configurações. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Visitante | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Usuário cadastrado | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Usuário de conta Google | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Usuário autenticado | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |
| Administrador do sistema | Conta tipo ADMIN_SISTEMA, voltada à administração global. Não recebe participação automática nas reuniões. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso CON, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-con-1.svg)

![Casos de uso CON, parte 2](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-con-2.svg)

![Casos de uso CON, parte 3](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-con-3.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-CON-01 | Cadastrar conta | Visitante | RF-CON-01 / SD-CON-01 |
| UC-CON-02 | Confirmar cadastro | Visitante | RF-CON-02 / SD-CON-02 |
| UC-CON-03 | Entrar com e-mail e senha | Usuário cadastrado | RF-CON-03 / SD-CON-03 |
| UC-CON-04 | Entrar com Google | Usuário de conta Google | RF-CON-04 / SD-CON-04 |
| UC-CON-05 | Solicitar recuperação de senha | Visitante | RF-CON-05 / SD-CON-05 |
| UC-CON-06 | Validar código de recuperação | Visitante | RF-CON-06 / SD-CON-06 |
| UC-CON-07 | Definir senha recuperada | Visitante | RF-CON-07 / SD-CON-07 |
| UC-CON-08 | Consultar perfil | Usuário autenticado | RF-CON-08 / SD-CON-08 |
| UC-CON-09 | Atualizar nome e tema | Usuário autenticado | RF-CON-09 / SD-CON-09 |
| UC-CON-10 | Solicitar troca de e-mail | Usuário autenticado | RF-CON-10 / SD-CON-10 |
| UC-CON-11 | Confirmar troca de e-mail | Usuário autenticado | RF-CON-11 / SD-CON-11 |
| UC-CON-12 | Alterar senha autenticado | Usuário autenticado | RF-CON-12 / SD-CON-12 |
| UC-CON-13 | Consultar usuários do sistema | Administrador do sistema | RF-CON-13 / SD-CON-13 |
| UC-CON-14 | Administrar cadastro de usuário | Administrador do sistema | RF-CON-14 / SD-CON-14 |
| UC-CON-15 | Desativar usuário | Administrador do sistema | RF-CON-15 / SD-CON-15 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-CON-01 — Cadastrar conta

| Campo | Especificação |
| --- | --- |
| Função | Cadastrar conta |
| Descrição | mensagem de cadastro e orientação para conferir e-mail; nenhum JWT nesta operação. Conta aguardando verificação. |
| Entradas | nome, email, senha e tema opcional; CreateUsuarioDto. |
| Origem | Visitante. TelaLogin / TelaPerfil. |
| Saída | mensagem de cadastro e orientação para conferir e-mail; nenhum JWT nesta operação. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /usuarios** → UsuariosController.criar() → UsuariosService.criar(). Normaliza email com trim e minúsculas, procura igualdade em usuarios.email e recusa duplicidade (409). Calcula bcrypt.hash(senha, 10), grava usuario com email_verificado=false e chama AuthService.enviarCodigoVerificacao(id). Este gera sete caracteres A–Z/0–9, grava SHA-256 e validade de 30 minutos e aguarda sendMail(). Se o envio lançar erro, descartarNaoVerificado(id) remove apenas o cadastro ainda não verificado e o controller responde 503. Não há fila de envio em segundo plano. |
| Pré-condição | Visitante com e-mail ainda não cadastrado; API com chave configurada. |
| Pós-condição | Conta aguardando verificação. |
| Efeitos colaterais | Envio de mensagem SMTP; sem SMTP o transporte JSON de desenvolvimento não entrega e-mail. |

#### SD-CON-01

[Implementação de UsuariosService.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L62).

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as UsuariosService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Cadastrar conta
    T->>T: api("/usuarios", "POST", corpo)
    Note over T,C: HTTP POST /usuarios, autenticação e DTO antes do controller
    T->>C: criar(createUsuarioDto)
    C->>S: criar(createUsuarioDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findOne({ email })
    D0-->>S: retorno da operação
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
      nome: createUsuarioDto.nome,
      email,
      senha_hash: senhaHash,
      tema: createUsuarioDto.tema,
      email_verificado: false,
    };
```

</details>

### RF-CON-02 — Confirmar cadastro

| Campo | Especificação |
| --- | --- |
| Função | Confirmar cadastro |
| Descrição | mensagem de confirmação. Conta pode realizar login. |
| Entradas | email e codigo; VerificarCadastroDto. |
| Origem | Visitante. TelaLogin / TelaPerfil. |
| Saída | mensagem de confirmação. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /auth/verificar-cadastro** → AuthController.verificarCadastro() → AuthService.verificarCadastro(). Normaliza o e-mail e o código, busca usuarios por email com os campos de verificação selecionados explicitamente. Exige sete caracteres válidos, correspondência SHA-256, email_verificado=false e expiração posterior ao instante da consulta. Grava email_verificado=true e remove hash e prazo por save(). Código incorreto, usado ou vencido retorna 400. |
| Pré-condição | Cadastro existente ainda não verificado. |
| Pós-condição | Conta pode realizar login. |
| Efeitos colaterais | Código consumido. |

#### SD-CON-02

[Implementação de AuthService.verificarCadastro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L293). Operações auxiliares chamadas pelo método: `hashToken()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante
    participant T as api (modulo do aplicativo)
    participant C as AuthController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Confirmar cadastro
    T->>T: api("/auth/verificar-cadastro", "POST", corpo)
    Note over T,C: HTTP POST /auth/verificar-cadastro, autenticação e DTO antes do controller
    T->>C: verificarCadastro(dto)
    C->>S: verificarCadastro(dto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findOne({ email })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-03 — Entrar com e-mail e senha

| Campo | Especificação |
| --- | --- |
| Função | Entrar com e-mail e senha |
| Descrição | access_token e usuario {id, nome, email, tipo, tema}. Sessão iniciada e navegação autenticada liberada. |
| Entradas | email e senha; LoginDto. |
| Origem | Usuário cadastrado. TelaLogin / TelaPerfil. |
| Saída | access_token e usuario {id, nome, email, tipo, tema}. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /auth/login** → AuthController.login() → AuthService.login(). Busca usuarios por igualdade do e-mail normalizado, seleciona +senha_hash, verifica ativo e email_verificado e compara senha usando bcrypt.compare(). Ausência, senha incorreta ou conta não disponível retornam 401. JwtService.signAsync({sub, email, tipo}) emite JWT com duração de uma hora. SessaoProvider.entrar(token) salva conecta_mais_token e confirma o perfil em GET /usuarios/me. |
| Pré-condição | Conta ativa, verificada e com senha local definida. |
| Pós-condição | Sessão iniciada e navegação autenticada liberada. |
| Efeitos colaterais | JWT armazenado em SecureStore no dispositivo e localStorage na web. |

#### SD-CON-03

[Implementação de AuthService.login()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L43).

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário cadastrado
    participant T as api (modulo do aplicativo)
    participant C as AuthController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    participant D1 as JwtService (jwtService)
    Note over U,T: Entrar com e-mail e senha
    T->>T: api("/auth/login", "POST", corpo)
    Note over T,C: HTTP POST /auth/login, autenticação e DTO antes do controller
    T->>C: login(loginDto)
    C->>S: login(loginDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findOne({ email })
    D0-->>S: retorno da operação
    S->>D1: signAsync(payload)
    D1-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-04 — Entrar com Google

| Campo | Especificação |
| --- | --- |
| Função | Entrar com Google |
| Descrição | access_token e dados básicos do usuário. Conta vinculada e sessão iniciada. |
| Entradas | id_token nativo ou code, redirect_uri e plataforma; GoogleLoginDto. |
| Origem | Usuário de conta Google. TelaLogin / TelaPerfil. |
| Saída | access_token e dados básicos do usuário. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /auth/google** → AuthController.loginComGoogle() → AuthService.loginComGoogle(). No fluxo nativo valida id_token em https://oauth2.googleapis.com/tokeninfo. No fluxo por código troca code em https://oauth2.googleapis.com/token e valida o ID token obtido. Confere aud, iss, exp e email_verified. Procura usuarios.google_id e depois email normalizado; vincula conta existente ou cria conta GOOGLE sem senha_hash, atualiza nome/avatar e emite JWT. Conta desativada é recusada. Os callbacks GET /auth/google/callback e /callback-web somente redirecionam code/state ao aplicativo; não criam a sessão por si. |
| Pré-condição | Conta Google com e-mail verificado e credenciais OAuth configuradas para a plataforma. |
| Pós-condição | Conta vinculada e sessão iniciada. |
| Efeitos colaterais | Pode criar usuário ou vincular Google à conta local (AMBOS). |

#### SD-CON-04

[Implementação de AuthService.loginComGoogle()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L99). Operações auxiliares chamadas pelo método: `validarIdTokenGoogle()`, `gerarRespostaLogin()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário de conta Google
    participant T as api (modulo do aplicativo)
    participant C as AuthController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Entrar com Google
    T->>T: api("/auth/google", "POST", corpo)
    Note over T,C: HTTP POST /auth/google, autenticação e DTO antes do controller
    T->>C: loginComGoogle(dto)
    C->>S: loginComGoogle(dto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findOne({ google_id: googleId })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-05 — Solicitar recuperação de senha

| Campo | Especificação |
| --- | --- |
| Função | Solicitar recuperação de senha |
| Descrição | mensagem genérica sem confirmar existência da conta. Solicitação registrada quando a conta é elegível. |
| Entradas | email; RecuperarContaDto. |
| Origem | Visitante. TelaLogin / TelaPerfil. |
| Saída | mensagem genérica sem confirmar existência da conta. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /auth/recuperar-conta** → AuthController.recuperarConta() → AuthService.solicitarRecuperacao(). Busca usuario ativo pelo e-mail normalizado. Devolve a mesma mensagem genérica se não encontrar. Quando encontra, gera código de sete caracteres, guarda SHA-256 em reset_senha_codigo_hash, limpa token anterior, define reset_senha_expira_em=agora+30 minutos e envia e-mail com sendMail(). |
| Pré-condição | Endereço de e-mail com formato válido. |
| Pós-condição | Solicitação registrada quando a conta é elegível. |
| Efeitos colaterais | Novo código substitui a recuperação anterior; envio depende de SMTP. |

#### SD-CON-05

[Implementação de AuthService.solicitarRecuperacao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L377). Operações auxiliares chamadas pelo método: `gerarCodigoVerificacao()`, `hashToken()`, `criarTransportador()`, `smtpConfigurado()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante
    participant T as api (modulo do aplicativo)
    participant C as AuthController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Solicitar recuperação de senha
    T->>T: api("/auth/recuperar-conta", "POST", corpo)
    Note over T,C: HTTP POST /auth/recuperar-conta, autenticação e DTO antes do controller
    T->>C: recuperarConta(recuperarContaDto)
    C->>S: solicitarRecuperacao(recuperarContaDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findOne({ email, ativo: true })
    D0-->>S: retorno da operação
    S->>S: gerarCodigoVerificacao()
    S->>S: criarTransportador()
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-06 — Validar código de recuperação

| Campo | Especificação |
| --- | --- |
| Função | Validar código de recuperação |
| Descrição | token temporário de 64 caracteres hexadecimais. Código consumido; token permite definir nova senha. |
| Entradas | email e codigo; VerificarRecuperacaoDto. |
| Origem | Visitante. TelaLogin / TelaPerfil. |
| Saída | token temporário de 64 caracteres hexadecimais. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /auth/verificar-recuperacao** → AuthController.verificarRecuperacao() → AuthService.verificarRecuperacao(). Busca usuário ativo por email e seleciona hash e expiração. Compara SHA-256 e prazo. Se válidos, gera randomBytes(32).toString("hex"), armazena seu SHA-256 em reset_senha_token_hash, apaga reset_senha_codigo_hash e preserva o prazo original. Erro retorna 400. |
| Pré-condição | Código válido dentro dos 30 minutos da solicitação. |
| Pós-condição | Código consumido; token permite definir nova senha. |
| Efeitos colaterais | Não inicia sessão. |

#### SD-CON-06

[Implementação de AuthService.verificarRecuperacao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L409). Operações auxiliares chamadas pelo método: `hashToken()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante
    participant T as api (modulo do aplicativo)
    participant C as AuthController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Validar código de recuperação
    T->>T: api("/auth/verificar-recuperacao", "POST", corpo)
    Note over T,C: HTTP POST /auth/verificar-recuperacao, autenticação e DTO antes do controller
    T->>C: verificarRecuperacao(dto)
    C->>S: verificarRecuperacao(dto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findOne({ email, ativo: true })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-07 — Definir senha recuperada

| Campo | Especificação |
| --- | --- |
| Função | Definir senha recuperada |
| Descrição | mensagem de senha redefinida. Nova senha substitui a anterior. |
| Entradas | token e nova_senha; RedefinirSenhaDto. |
| Origem | Visitante. TelaLogin / TelaPerfil. |
| Saída | mensagem de senha redefinida. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /auth/redefinir-senha** → AuthController.redefinirSenha() → AuthService.redefinirSenha(). Busca usuarios por reset_senha_token_hash=SHA-256(token), reset_senha_expira_em maior que agora e ativo=true. Calcula bcrypt.hash(nova_senha,10), grava senha_hash e apaga token e expiração. Retorna 400 se não houver correspondência. O usuário volta ao login. |
| Pré-condição | Token temporário válido. |
| Pós-condição | Nova senha substitui a anterior. |
| Efeitos colaterais | Token de recuperação consumido; não há revogação global dos JWTs previamente emitidos. |

#### SD-CON-07

[Implementação de AuthService.redefinirSenha()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L431). Operações auxiliares chamadas pelo método: `hashToken()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante
    participant T as api (modulo do aplicativo)
    participant C as AuthController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Definir senha recuperada
    T->>T: api("/auth/redefinir-senha", "POST", corpo)
    Note over T,C: HTTP POST /auth/redefinir-senha, autenticação e DTO antes do controller
    T->>C: redefinirSenha(redefinirSenhaDto)
    C->>S: redefinirSenha(redefinirSenhaDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: hashToken(redefinirSenhaDto.token)
    S->>D0: findOne(argumento1)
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
        reset_senha_token_hash: tokenHash,
        reset_senha_expira_em: { $gt: new Date() },
        ativo: true,
      };
```

</details>

### RF-CON-08 — Consultar perfil

| Campo | Especificação |
| --- | --- |
| Função | Consultar perfil |
| Descrição | perfil com _id, nome, email, tipo, tema, ativo e demais campos públicos do schema. Perfil exibido sem alterar cadastro. |
| Entradas | JWT; nenhum ID de terceiro no corpo. |
| Origem | Usuário autenticado. TelaLogin / TelaPerfil. |
| Saída | perfil com _id, nome, email, tipo, tema, ativo e demais campos públicos do schema. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **GET /usuarios/me** → UsuariosController.buscarMeuPerfil() → UsuariosService.buscarPorId(). JwtAuthGuard verifica assinatura e expiração, consulta usuario ativo pelo sub e usa o tipo atual do banco. UsuariosService.buscarPorId(sub) executa findById(). Campos com select:false, como senha_hash e hashes de recuperação, não são retornados. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Perfil exibido sem alterar cadastro. |
| Efeitos colaterais | Nenhum além das alterações expressamente descritas. |

#### SD-CON-08

[Implementação de UsuariosService.buscarPorId()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L88). Operações auxiliares chamadas pelo método: `validarId()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário autenticado
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as UsuariosService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Consultar perfil
    T->>T: api("/usuarios/me", "GET", corpo)
    Note over T,C: HTTP GET /usuarios/me, autenticação e DTO antes do controller
    T->>C: buscarMeuPerfil(requisicao)
    C->>S: buscarPorId(requisicao.usuario.sub)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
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

### RF-CON-09 — Atualizar nome e tema

| Campo | Especificação |
| --- | --- |
| Função | Atualizar nome e tema |
| Descrição | perfil atualizado. Nome e/ou tema persistidos em usuarios. |
| Entradas | nome e/ou tema; AtualizarPerfilDto. |
| Origem | Usuário autenticado. TelaLogin / TelaPerfil. |
| Saída | perfil atualizado. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **PATCH /usuarios/me** → UsuariosController.atualizarMeuPerfil() → UsuariosService.atualizarPerfil(). Busca usuario por sub. Se email for informado com valor, recusa a alteração por esta rota e orienta o fluxo por código. Atribui nome.trim() e/ou tema e executa save(). Na tela, a confirmação local usa autenticarComDispositivo(); essa confirmação é executada no cliente e não é uma prova biométrica enviada ao servidor. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Nome e/ou tema persistidos em usuarios. |
| Efeitos colaterais | A preferência visual é aplicada conforme TemaContext; a chave local consta no catálogo técnico. |

#### SD-CON-09

[Implementação de UsuariosService.atualizarPerfil()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L154). Operações auxiliares chamadas pelo método: `validarId()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário autenticado
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as UsuariosService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Atualizar nome e tema
    T->>T: api("/usuarios/me", "PATCH", corpo)
    Note over T,C: HTTP PATCH /usuarios/me, autenticação e DTO antes do controller
    T->>C: atualizarMeuPerfil(requisicao, atualizarPerfilDto)
    C->>S: atualizarPerfil(requisicao.usuario.sub, atualizarPerfilDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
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

### RF-CON-10 — Solicitar troca de e-mail

| Campo | Especificação |
| --- | --- |
| Função | Solicitar troca de e-mail |
| Descrição | mensagem de envio. Troca pendente. |
| Entradas | email; SolicitarAlteracaoEmailDto. |
| Origem | Usuário autenticado. TelaLogin / TelaPerfil. |
| Saída | mensagem de envio. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /usuarios/me/email/solicitar** → UsuariosController.solicitarAlteracaoEmail() → AuthService.solicitarAlteracaoEmail(). Normaliza novo e-mail, exige que seja diferente do atual e verifica ausência de outro usuario com o mesmo email. Grava email_pendente, email_pendente_codigo_hash=SHA-256(codigo) e email_pendente_expira_em=agora+30 minutos; envia código para o novo endereço. O email usado para login permanece inalterado até a confirmação. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Troca pendente. |
| Efeitos colaterais | Envio SMTP e substituição de eventual solicitação anterior. |

#### SD-CON-10

[Implementação de AuthService.solicitarAlteracaoEmail()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L309). Operações auxiliares chamadas pelo método: `gerarCodigoVerificacao()`, `hashToken()`, `criarTransportador()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário autenticado
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Solicitar troca de e-mail
    T->>T: api("/usuarios/me/email/solicitar", "POST", corpo)
    Note over T,C: HTTP POST /usuarios/me/email/solicitar, autenticação e DTO antes do controller
    T->>C: solicitarAlteracaoEmail(requisicao, dto)
    C->>S: solicitarAlteracaoEmail(requisicao.usuario.sub, dto.email)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findById(id)
    D0-->>S: retorno da operação
    S->>D0: findOne({ email, _id: { $ne: id } })
    D0-->>S: retorno da operação
    S->>S: gerarCodigoVerificacao()
    S->>S: criarTransportador()
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-11 — Confirmar troca de e-mail

| Campo | Especificação |
| --- | --- |
| Função | Confirmar troca de e-mail |
| Descrição | mensagem e email atualizado. Novo endereço passa a identificar a conta. |
| Entradas | email e codigo; ConfirmarAlteracaoEmailDto. |
| Origem | Usuário autenticado. TelaLogin / TelaPerfil. |
| Saída | mensagem e email atualizado. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **POST /usuarios/me/email/confirmar** → UsuariosController.confirmarAlteracaoEmail() → AuthService.confirmarAlteracaoEmail(). Busca por sub selecionando os campos pendentes. Exige igualdade do novo email, código de sete caracteres com hash correspondente e validade futura. Reconfere duplicidade, atribui email, email_verificado=true, limpa os três campos pendentes e salva. Código incorreto/expirado ou email ocupado retorna 400. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Novo endereço passa a identificar a conta. |
| Efeitos colaterais | Código pendente consumido. |

#### SD-CON-11

[Implementação de AuthService.confirmarAlteracaoEmail()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L342). Operações auxiliares chamadas pelo método: `hashToken()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário autenticado
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as AuthService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Confirmar troca de e-mail
    T->>T: api("/usuarios/me/email/confirmar", "POST", corpo)
    Note over T,C: HTTP POST /usuarios/me/email/confirmar, autenticação e DTO antes do controller
    T->>C: confirmarAlteracaoEmail(requisicao, dto)
    C->>S: confirmarAlteracaoEmail(requisicao.usuario.sub, dto.email, dto.codigo)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>D0: findById(id)
    D0-->>S: retorno da operação
    S->>D0: findOne({ email, _id: { $ne: id } })
    D0-->>S: retorno da operação
    alt operação aceita
        S-->>C: resultado
        C-->>T: 201 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-12 — Alterar senha autenticado

| Campo | Especificação |
| --- | --- |
| Função | Alterar senha autenticado |
| Descrição | mensagem de senha alterada. Nova senha persistida e nova autenticação solicitada pelo app. |
| Entradas | senha_atual e nova_senha; AlterarSenhaDto. |
| Origem | Usuário autenticado. TelaLogin / TelaPerfil. |
| Saída | mensagem de senha alterada. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **PATCH /usuarios/me/senha** → UsuariosController.alterarMinhaSenha() → UsuariosService.alterarSenha(). Seleciona +senha_hash pelo sub. Recusa conta sem senha local, senha atual incorreta ou nova senha igual à atual usando bcrypt.compare(). Grava bcrypt.hash(nova_senha,10). O frontend encerra a sessão local depois do sucesso; a API não mantém lista de revogação dos JWTs de outros dispositivos. |
| Pré-condição | Conta ativa e autenticação válida; permissões descritas na ação. |
| Pós-condição | Nova senha persistida e nova autenticação solicitada pelo app. |
| Efeitos colaterais | Sessão local removida pelo frontend. |

#### SD-CON-12

[Implementação de UsuariosService.alterarSenha()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L181). Operações auxiliares chamadas pelo método: `validarId()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário autenticado
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as UsuariosService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Alterar senha autenticado
    T->>T: api("/usuarios/me/senha", "PATCH", corpo)
    Note over T,C: HTTP PATCH /usuarios/me/senha, autenticação e DTO antes do controller
    T->>C: alterarMinhaSenha(requisicao, alterarSenhaDto)
    C->>S: alterarSenha(requisicao.usuario.sub, alterarSenhaDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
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

### RF-CON-13 — Consultar usuários do sistema

| Campo | Especificação |
| --- | --- |
| Função | Consultar usuários do sistema |
| Descrição | lista de usuários ou cadastro selecionado. Consulta sem alteração. |
| Entradas | Nenhum filtro nesta rota. |
| Origem | Administrador do sistema. TelaLogin / TelaPerfil. |
| Saída | lista de usuários ou cadastro selecionado. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **GET /usuarios** → UsuariosController.listar() → UsuariosService.listar(). AdminSistemaGuard exige tipo ADMIN_SISTEMA. UsuariosService.listar() consulta usuarios.find(), ordena criado_em decrescente e respeita campos select:false. GET /usuarios/:id usa buscarPorId(id), valida ObjectId e retorna 404 se ausente. |
| Pré-condição | Administrador do sistema autenticado. Tipo ADMIN_SISTEMA. |
| Pós-condição | Consulta sem alteração. |
| Efeitos colaterais | Nenhum. |

#### SD-CON-13

[Implementação de UsuariosService.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L84).

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as UsuariosService
    Note over U,T: Consultar usuários do sistema
    T->>T: api("/usuarios", "GET", corpo)
    Note over T,C: HTTP GET /usuarios, autenticação e DTO antes do controller
    T->>C: listar()
    C->>S: listar()
    Note over S: Regras, filtros e gravações detalhados no campo Ação de RF-CON-13
    alt operação aceita
        S-->>C: resultado
        C-->>T: 200 e resposta descrita no requisito
    else condição de recusa
        S-->>C: exceção de validação, acesso ou conflito
        C-->>T: status e mensagem
    end
```

### RF-CON-14 — Administrar cadastro de usuário

| Campo | Especificação |
| --- | --- |
| Função | Administrar cadastro de usuário |
| Descrição | usuário atualizado. Alterações administrativas gravadas. |
| Entradas | id e UpdateUsuarioDto. |
| Origem | Administrador do sistema. TelaLogin / TelaPerfil. |
| Saída | usuário atualizado. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **PATCH /usuarios/:id** → UsuariosController.atualizar() → UsuariosService.atualizar(). Valida id, carrega cadastro com senha_hash e confere duplicidade quando email muda. Atualiza somente campos nome, email, tipo, tema, ativo e senha previstos no DTO. Senha é convertida por bcrypt.hash(senha,10); save() persiste e uma nova busca devolve os campos públicos. Este endpoint administrativo não usa o fluxo de confirmação de email do perfil pessoal. |
| Pré-condição | Administrador do sistema autenticado; usuário existente. Tipo ADMIN_SISTEMA. |
| Pós-condição | Alterações administrativas gravadas. |
| Efeitos colaterais | Pode alterar permissão, ativação e credenciais. |

#### SD-CON-14

[Implementação de UsuariosService.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L100). Operações auxiliares chamadas pelo método: `validarId()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as UsuariosService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Administrar cadastro de usuário
    T->>T: api("/usuarios/:id", "PATCH", corpo)
    Note over T,C: HTTP PATCH /usuarios/:id, autenticação e DTO antes do controller
    T->>C: atualizar(id, updateUsuarioDto)
    C->>S: atualizar(id, updateUsuarioDto)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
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

### RF-CON-15 — Desativar usuário

| Campo | Especificação |
| --- | --- |
| Função | Desativar usuário |
| Descrição | mensagem e usuário desativado. Conta sem acesso ativo. |
| Entradas | id do usuário. |
| Origem | Administrador do sistema. TelaLogin / TelaPerfil. |
| Saída | mensagem e usuário desativado. |
| Destino | TelaLogin / TelaPerfil; persistência somente quando descrita na Ação. |
| Ação | **DELETE /usuarios/:id** → UsuariosController.remover() → UsuariosService.remover(). Valida id e executa usuarios.findByIdAndUpdate(id,{ativo:false},{new:true}). Não remove fisicamente o cadastro. As chamadas protegidas seguintes são recusadas por JwtAuthGuard porque este consulta ativo no banco. |
| Pré-condição | Administrador do sistema autenticado. Tipo ADMIN_SISTEMA. |
| Pós-condição | Conta sem acesso ativo. |
| Efeitos colaterais | Referências históricas ao usuário permanecem. |

#### SD-CON-15

[Implementação de UsuariosService.remover()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L212). Operações auxiliares chamadas pelo método: `validarId()`. As condições de execução estão descritas na Ação; esses auxiliares não constituem novos casos de uso.

```mermaid
sequenceDiagram
    autonumber
    actor U as Administrador do sistema
    participant T as api (modulo do aplicativo)
    participant C as UsuariosController
    participant S as UsuariosService
    participant D0 as Model<UsuarioDocument> (usuarioModel)
    Note over U,T: Desativar usuário
    T->>T: api("/usuarios/:id", "DELETE", corpo)
    Note over T,C: HTTP DELETE /usuarios/:id, autenticação e DTO antes do controller
    T->>C: remover(id)
    C->>S: remover(id)
    Note over S: Caminho aceito, verificações condicionais no campo Ação
    S->>S: validarId(id)
    S->>D0: findByIdAndUpdate(id, argumento1, argumento2)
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
    class UsuariosController {
        +criar()
        +buscarMeuPerfil()
        +atualizarMeuPerfil()
        +solicitarAlteracaoEmail()
        +confirmarAlteracaoEmail()
        +alterarMinhaSenha()
        +listar()
        +atualizar()
        +remover()
    }
    class AuthController {
        +verificarCadastro()
        +login()
        +loginComGoogle()
        +recuperarConta()
        +verificarRecuperacao()
        +redefinirSenha()
    }
    class UsuariosService {
        +criar()
        +buscarPorId()
        +atualizarPerfil()
        +alterarSenha()
        +listar()
        +atualizar()
        +remover()
    }
    class AuthService {
        +verificarCadastro()
        +login()
        +loginComGoogle()
        +solicitarRecuperacao()
        +verificarRecuperacao()
        +redefinirSenha()
        +solicitarAlteracaoEmail()
        +confirmarAlteracaoEmail()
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
    UsuariosController ..> UsuariosService : delega
    UsuariosController ..> AuthService : delega
    AuthController ..> AuthService : delega
    UsuariosService ..> Usuario : utiliza modelo
    AuthService ..> Usuario : utiliza modelo
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| [AuthController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.controller.ts#L13) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [AuthService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.service.ts#L30) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `login()`, `verificarCadastro()`, `solicitarRecuperacao()`, `verificarRecuperacao()`, `redefinirSenha()`, `loginComGoogle()`, `solicitarAlteracaoEmail()`, `confirmarAlteracaoEmail()` |
| [UsuariosController](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L25) | Recebe parâmetros/DTOs nas rotas do catálogo e delega ao serviço. |
| [UsuariosService](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.service.ts#L27) | Executa as regras detalhadas na Ação de cada RF. Métodos públicos: `criar()`, `listar()`, `buscarPorId()`, `atualizarPerfil()`, `alterarSenha()`, `atualizar()`, `remover()` |

[Usuario](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/schemas/usuario.schema.ts#L23): Conta de acesso e preferências pessoais; não representa um vínculo com uma organização. Atributos, tipos, limites, valores iniciais e referências estão em [Modelo de dados — Usuario](Modelo-de-dados).

## Contratos e rotas

| HTTP e caminho | Controller → serviço | Guardas adicionais |
| --- | --- | --- |
| `POST /auth/login` | [AuthController.login()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.controller.ts#L20) → AuthService.login() | Sem JWT nesta rota; chave da API continua obrigatória. |
| `POST /auth/verificar-cadastro` | [AuthController.verificarCadastro()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.controller.ts#L25) → AuthService.verificarCadastro() | Sem JWT nesta rota; chave da API continua obrigatória. |
| `POST /auth/recuperar-conta` | [AuthController.recuperarConta()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.controller.ts#L30) → AuthService.solicitarRecuperacao() | Sem JWT nesta rota; chave da API continua obrigatória. |
| `POST /auth/verificar-recuperacao` | [AuthController.verificarRecuperacao()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.controller.ts#L35) → AuthService.verificarRecuperacao() | Sem JWT nesta rota; chave da API continua obrigatória. |
| `POST /auth/redefinir-senha` | [AuthController.redefinirSenha()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.controller.ts#L40) → AuthService.redefinirSenha() | Sem JWT nesta rota; chave da API continua obrigatória. |
| `POST /auth/google` | [AuthController.loginComGoogle()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/auth.controller.ts#L70) → AuthService.loginComGoogle() | Sem JWT nesta rota; chave da API continua obrigatória. |
| `POST /usuarios` | [UsuariosController.criar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L32) → UsuariosService.criar() | Sem JWT nesta rota; chave da API continua obrigatória. |
| `GET /usuarios` | [UsuariosController.listar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L49) → UsuariosService.listar() | @UseGuards(JwtAuthGuard, AdminSistemaGuard) |
| `GET /usuarios/me` | [UsuariosController.buscarMeuPerfil()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L55) → UsuariosService.buscarPorId() | @UseGuards(JwtAuthGuard) |
| `PATCH /usuarios/me` | [UsuariosController.atualizarMeuPerfil()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L61) → UsuariosService.atualizarPerfil() | @UseGuards(JwtAuthGuard) |
| `POST /usuarios/me/email/solicitar` | [UsuariosController.solicitarAlteracaoEmail()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L70) → AuthService.solicitarAlteracaoEmail() | @UseGuards(JwtAuthGuard) |
| `POST /usuarios/me/email/confirmar` | [UsuariosController.confirmarAlteracaoEmail()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L79) → AuthService.confirmarAlteracaoEmail() | @UseGuards(JwtAuthGuard) |
| `PATCH /usuarios/me/senha` | [UsuariosController.alterarMinhaSenha()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L92) → UsuariosService.alterarSenha() | @UseGuards(JwtAuthGuard) |
| `PATCH /usuarios/:id` | [UsuariosController.atualizar()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L107) → UsuariosService.atualizar() | @UseGuards(JwtAuthGuard, AdminSistemaGuard) |
| `DELETE /usuarios/:id` | [UsuariosController.remover()](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/usuarios.controller.ts#L116) → UsuariosService.remover() | @UseGuards(JwtAuthGuard, AdminSistemaGuard) |

### LoginDto

[LoginDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/dto/login.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |
| senha | string | @IsString({ message: 'Informe a senha' }); @MinLength(6, { message: 'A senha deve ter pelo menos 6 caracteres' }) |

### VerificarCadastroDto

[VerificarCadastroDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/dto/verificar-cadastro.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |
| codigo | string | @IsString({ message: 'Informe o código' }); @Length(8, 8, { message: 'Código inválido' }) |

### RecuperarContaDto

[RecuperarContaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/dto/recuperar-conta.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |

### VerificarRecuperacaoDto

[VerificarRecuperacaoDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/dto/verificar-recuperacao.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |
| codigo | string | @IsString({ message: 'Informe o código' }); @Length(7, 8, { message: 'Código inválido' }) |

### RedefinirSenhaDto

[RedefinirSenhaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/dto/redefinir-senha.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| token | string | @IsString({ message: 'Solicitação de redefinição inválida' }) |
| nova_senha | string | @IsString({ message: 'Informe a nova senha' }); @MinLength(8, { message: 'A nova senha deve ter pelo menos 8 caracteres' }) |

### GoogleLoginDto

[GoogleLoginDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/auth/dto/google-login.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| code | string | @IsString({ message: 'Código de autorização inválido' }); @IsOptional() |
| redirect_uri | string | @IsString({ message: 'Endereço de retorno inválido' }); @IsNotEmpty({ message: 'Endereço de retorno inválido' }); @IsOptional() |
| id_token | string | @IsString({ message: 'ID Token inválido' }); @IsOptional() |
| plataforma | 'web' &#124; 'ios' &#124; 'android' | @IsString({ message: 'Plataforma inválida' }); @IsOptional(); @IsIn(['web', 'ios', 'android'], { message: 'Plataforma deve ser web, ios ou android' }) |

### CreateUsuarioDto

[CreateUsuarioDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/dto/create-usuario.dto.ts#L11) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| nome | string | @IsString({ message: 'Informe o nome' }); @MinLength(2, { message: 'O nome deve ter pelo menos 2 caracteres' }) |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |
| senha | string | @IsString({ message: 'Informe a senha' }); @MinLength(8, { message: 'A senha deve ter pelo menos 8 caracteres' }) |
| tema | TemaUsuario | @IsOptional(); @IsEnum(TemaUsuario, { message: 'Tema deve ser claro, escuro ou sistema' }) |

### AtualizarPerfilDto

[AtualizarPerfilDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/dto/atualizar-perfil.dto.ts#L5) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| nome | string | @IsOptional(); @IsString({ message: 'Informe o nome' }); @MinLength(2, { message: 'O nome deve ter pelo menos 2 caracteres' }) |
| email | string | @IsOptional(); @IsEmail({}, { message: 'Informe um e-mail válido' }) |
| tema | TemaUsuario | @IsOptional(); @IsEnum(TemaUsuario, { message: 'Tema deve ser claro, escuro ou sistema' }) |

### SolicitarAlteracaoEmailDto

[SolicitarAlteracaoEmailDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/dto/solicitar-alteracao-email.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |

### ConfirmarAlteracaoEmailDto

[ConfirmarAlteracaoEmailDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/dto/confirmar-alteracao-email.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| email | string | @IsEmail({}, { message: 'Informe um e-mail válido' }) |
| codigo | string | @IsString({ message: 'Informe o código' }); @Length(7, 8, { message: 'Código inválido' }) |

### AlterarSenhaDto

[AlterarSenhaDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/dto/alterar-senha.dto.ts#L3) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| senha_atual | string | @IsString({ message: 'Informe a senha atual' }) |
| nova_senha | string | @IsString({ message: 'Informe a nova senha' }); @MinLength(8, { message: 'A nova senha deve ter pelo menos 8 caracteres' }) |

### UpdateUsuarioDto

[UpdateUsuarioDto](https://github.com/Conecta-IFSP/BACKEND/blob/08a5b3ed9e6d9e194e6bd7b05739063a8743424d/src/usuarios/dto/update-usuario.dto.ts#L12) define o contrato de entrada. Campos sem `IsOptional`/`ValidateIf` são validados mesmo quando omitidos; opcionais seguem a condição declarada. As regras abaixo são as expressões do DTO, e não restrições SQL.

| Campo | Tipo TypeScript | Validação e transformação |
| --- | --- | --- |
| nome | string | @IsOptional(); @IsString({ message: 'Informe o nome' }); @MinLength(2, { message: 'O nome deve ter pelo menos 2 caracteres' }) |
| email | string | @IsOptional(); @IsEmail({}, { message: 'Informe um e-mail válido' }) |
| senha | string | @IsOptional(); @IsString({ message: 'Informe a senha' }); @MinLength(8, { message: 'A senha deve ter pelo menos 8 caracteres' }) |
| tipo | TipoUsuario | @IsOptional(); @IsEnum(TipoUsuario, { message: 'Tipo deve ser USUARIO ou ADMIN_SISTEMA' }) |
| tema | TemaUsuario | @IsOptional(); @IsEnum(TemaUsuario, { message: 'Tema deve ser claro, escuro ou sistema' }) |
| ativo | boolean | @IsOptional(); @IsBoolean({ message: 'Informe se a conta está ativa' }) |

## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.

<details>
<summary>Argumentos utilizados nesta sequência</summary>

Os nomes abaixo abreviam expressões literais do método para manter o diagrama legível. Não são parâmetros adicionais da API. Encadeamentos de consulta como select(), populate(), sort(), lean() e exec() permanecem no método vinculado; filtros e ordenação estão descritos na Ação.

```typescript
const argumento1 = {
          ativo: false,
        };

const argumento2 = {
          new: true,
        };
```

</details>
