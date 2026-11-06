## 1. Arquitetura

```mermaid
flowchart LR
    U[Usuário] --> APP[Aplicativo Expo / React Native]
    APP -->|HTTP + X-API-Key + JWT quando autenticado| API[API NestJS]
    API -->|Mongoose| DB[(MongoDB)]
    API -->|SMTP| MAIL[Servidor de e-mail]
    APP -->|OAuth 2.0 / OpenID Connect| GOOGLE[Google]
    API -->|token e tokeninfo| GOOGLE
```

O frontend é uma aplicação React Native com Expo Router. O backend é uma API REST NestJS. O MongoDB persiste `usuarios`, `organizacoes`, `comissoes` e `reunioes`; vínculos, participantes, presenças e atas são subdocumentos embutidos.

## 2. Camadas do frontend

| Camada      | Responsabilidade                      | Exemplos                                                         |
| ----------- | ------------------------------------- | ---------------------------------------------------------------- |
| Rotas/telas | interação, formulários e navegação    | `src/app/login`, `src/app/(abas)`, `src/app/reunioes`            |
| Componentes | elementos reutilizáveis e responsivos | `CampoTexto`, `Confirmacao`, `TelaComCabecalho`, `FolhaInferior` |
| Contextos   | sessão, tema e mensagens              | `SessaoContext`, `TemaContext`, `ToastContext`                   |
| Serviços    | HTTP, OAuth e autenticação local      | `api.ts`, `google.ts`, `autenticacao-local.ts`                   |
| Utilitários | validações e regras de apresentação   | `validacao.ts`, `reunioes.ts`, `sugestoes-horario.ts`            |

Os formulários usam `react-hook-form`; a tela principal usa `react-native-keyboard-controller` para evitar que o teclado cubra campos no Android. Telas com dados mutáveis usam `useFocusEffect` para recarregar ao receber foco.

## 3. Camadas do backend

| Camada         | Responsabilidade                                                           |
| -------------- | -------------------------------------------------------------------------- |
| Controllers    | mapear rotas, DTOs, parâmetros e guards                                    |
| DTOs           | validar e transformar entradas com `class-validator` e `class-transformer` |
| Services       | aplicar regras de negócio e coordenar persistência                         |
| Schemas/Models | definir documentos e operações Mongoose                                    |
| Guards         | validar chave da API, JWT, tipo de usuário e vínculo                       |

O `ValidationPipe` global usa `whitelist: true` e `transform: true`: propriedades sem decoradores são removidas e valores compatíveis podem ser transformados antes do controller.

## 4. Proteção das requisições

1. `ApiKeyGuard` global exige `X-API-Key` em todas as requisições, exceto `OPTIONS` e os dois callbacks GET do Google.
2. Rotas privadas aplicam `JwtAuthGuard`, que valida o Bearer JWT, o `sub`, a existência e o estado ativo da conta.
3. `AdminSistemaGuard` e `UsuarioComumGuard` restringem o tipo de conta.
4. Os services validam autorização de domínio, como ser administrador aprovado da organização ou responsável da comissão.

O JWT expira em **1 hora**. No aplicativo nativo ele é salvo por `expo-secure-store`; na web, por `localStorage`. A sessão é revalidada ao abrir o aplicativo, ao voltar ao primeiro plano e a cada 30 segundos.

> Limite conhecido: `EXPO_PUBLIC_API_ACCESS_TOKEN` é incorporado ao aplicativo e não deve ser tratado como credencial secreta. Ele bloqueia clientes sem a chave configurada, mas não substitui JWT, autorização por papel nem TLS.


- [Tecnologias](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Tecnologias)
