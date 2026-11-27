# Informações do sistema

> Padrão da disciplina · Módulo SIS · Incremento 1 · Revisado em 27/11/2026

## Resumo

O administrador do sistema tem uma tela própria, chamada "Sistema", aberta pelo item "Sistema" da tela inicial, que tem a descrição "Informações do sistema, status, relatórios e reset.". A tela reúne cinco cartões. "Sobre o sistema" mostra o nome, as versões do aplicativo e da API, o ambiente, quando a API foi iniciada e o fuso horário. "Tecnologias" lista as bibliotecas do servidor e do aplicativo, com as versões. "Servidor" mostra o sistema operacional, o processador, a CPU e a memória em uso e há quanto tempo o computador e a API estão ligados. "Banco de dados" diz se o MongoDB respondeu, em quanto tempo e quanto espaço ocupa. "Relatórios" traz os totais de usuários, organizações, comissões, reuniões e atas, por situação. A mesma tela tem dois botões que alteram o banco: "Popular dados de teste", que cria três contas, uma organização aprovada e uma comissão depois que o administrador toca em "Confirmar" num diálogo, e "Resetar sistema", que apaga os dados de uso e mantém só as contas de administrador do sistema. Para resetar, o administrador digita "RESET" e a própria senha num cartão de confirmação; a API confere as duas coisas, e a senha é comparada com o hash guardado na conta.

## Escopo

- consultar as informações sobre o sistema: versões, tecnologias e dados fixos do servidor;
- consultar o status do servidor: CPU e memória em uso, tempo ativo do computador e da API, e a situação do banco de dados;
- consultar os totais de usuários, organizações, comissões, reuniões e atas, por situação;
- criar os dados de teste definidos na configuração do servidor;
- apagar os dados de uso, preservando as contas de administrador do sistema, depois de digitar "RESET" e a senha do administrador.

Limitações conhecidas, descritas no campo de cada requisito em [Requisitos funcionais](Incremento-1-Informacoes-do-sistema-2-Requisitos-funcionais): o reset não usa transação, não há limite de tentativas de senha no reset, e as versões das bibliotecas mostradas são as declaradas no `package.json`, não necessariamente as instaladas.

O cadastro e a troca de tipo das contas, inclusive a criação do primeiro administrador do sistema, estão em [Cadastro de usuário](Incremento-1-Cadastro-de-usuario). A aprovação de organizações, também feita pelo administrador do sistema, está em [Cadastro de organização](Incremento-1-Cadastro-de-organizacao).

## Atores

| Ator                     | Quem é no sistema                                                        | O que faz neste módulo                                                                         |
| ------------------------ | ------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| Administrador do sistema | Usuário ativo cujo campo `tipo` é `ADMIN_SISTEMA` na coleção `usuarios`. | Consulta as informações, o status e os relatórios, cria os dados de teste e reseta o sistema. |

O usuário comum (`tipo` igual a `USUARIO`) não vê o item "Sistema", não consegue abrir a tela e recebe recusa da API em todas as rotas deste módulo.

## Índice padronizado

|  Nº | Artefato                                                                              | Finalidade                                               |
| --: | ------------------------------------------------------------------------------------- | -------------------------------------------------------- |
|   1 | [Casos de uso](Incremento-1-Informacoes-do-sistema-1-Casos-de-uso)                              | Diagrama, ator e requisitos de usuário.                  |
|   2 | [Requisitos funcionais](Incremento-1-Informacoes-do-sistema-2-Requisitos-funcionais)         | Cada caso de uso no formulário padrão.                   |
|   3 | [Diagrama de classes](Incremento-1-Informacoes-do-sistema-3-Diagrama-de-classes)                | Telas, guards, controller, serviço e modelos envolvidos. |
|   3 | [Dicionário de classes](Incremento-1-Informacoes-do-sistema-3-Dicionario-de-classes)      | Atributos, tipos e operações de cada classe.             |
|   4 | [Diagrama relacional](Incremento-1-Informacoes-do-sistema-4-Diagrama-relacional)             | Visão lógica das coleções contadas, criadas e apagadas.  |
|   4 | [Dicionário relacional](Incremento-1-Informacoes-do-sistema-4-Dicionario-relacional)   | Campo a campo: tipo, nulo, chaves e geração de valores.  |
|   5 | [Requisitos não funcionais](Incremento-1-Informacoes-do-sistema-5-Requisitos-nao-funcionais) | Critérios de qualidade com medida e verificação.         |
|   6 | [Diagramas de sequência](Incremento-1-Informacoes-do-sistema-6-Diagramas-de-sequencia)          | Mensagens entre tela, API, guards, serviço e banco.      |
|   7 | [Testes](Incremento-1-Informacoes-do-sistema-7-Testes)                                       | Testes automatizados e roteiros executados.              |

## Rastreabilidade

| Caso de uso | Requisito | Sequência | Testes                                                                                                          |
| ----------- | --------- | --------- | --------------------------------------------------------------------------------------------------------------- |
| UC-SIS-01   | RF-SIS-01 | SD-SIS-01 | CT-SIS-01, CT-SIS-06, CT-SIS-08, CT-SIS-09, CT-SIS-16                                                           |
| UC-SIS-02   | RF-SIS-02 | SD-SIS-02 | CT-SIS-02, CT-SIS-06, CT-SIS-08, CT-SIS-09, CT-SIS-16                                                           |
| UC-SIS-03   | RF-SIS-03 | SD-SIS-03 | CT-SIS-03, CT-SIS-06, CT-SIS-08, CT-SIS-14, CT-SIS-18                                                           |
| UC-SIS-04   | RF-SIS-04 | SD-SIS-04 | CT-SIS-04, CT-SIS-05, CT-SIS-06, CT-SIS-07, CT-SIS-08, CT-SIS-10 a CT-SIS-13, CT-SIS-15, CT-SIS-17, CT-SIS-19 |
| UC-SIS-05   | RF-SIS-05 | SD-SIS-05 | CT-SIS-06, CT-SIS-08, CT-SIS-09, CT-SIS-16                                                                      |

CT-SIS-01 a CT-SIS-05 e CT-SIS-12 a CT-SIS-14 foram executados em versões da tela e da API anteriores à atual; o registro de cada um continua em [Testes](Incremento-1-Informacoes-do-sistema-7-Testes), marcado como de versão substituída.

## Base de conferência

BACKEND e FRONTEND conferidos em 27/11/2026 na branch `main`, com a versão de Informações do Sistema escrita pelo Ruan Frazão em 26/11/2026, integrada em 27/11/2026 com os ajustes que a mantêm exatamente. As mudanças seguintes não alteram os arquivos deste módulo: a votação com voto em branco e nulo; no backend, o `BACKEND/.env.example`, que passou a listar, sem valores, as sete variáveis lidas por `popularDadosDeTeste` (`TEST_USERS_PASSWORD` e `TEST_USER_*`); no frontend, o aviso e o cartão da votação iniciada, um estilo do cartão de "Suas organizações" e as correções do FRONTEND `db5b2fe`, de 27/11/2026: a presença na tela da reunião, a `FolhaInferior`, a entrega do PDF e o desbloqueio da sessão salva em `FRONTEND/src/app/_layout.tsx` (RF-USR-04); deste arquivo, o módulo usa só a rota `sistema` dentro do `Stack.Protected` do administrador do sistema, que não mudou. O diagrama de classes, o dicionário de classes e as sequências foram revistos sobre a versão final de 27/11/2026 e não mudam. A versão do Ruan substituiu a anterior, de 26/11/2026, em que o reset pedia a palavra "RESETAR" numa folha inferior e a biometria do aparelho, e a tela não tinha o cartão "Sobre o sistema". Os arquivos principais são `BACKEND/src/sistema/sistema.controller.ts`, `BACKEND/src/sistema/sistema.service.ts`, `BACKEND/src/sistema/dto/resetar-sistema.dto.ts`, `BACKEND/src/sistema/sistema.spec.ts`, `BACKEND/src/auth/admin-sistema.guard.ts`, `BACKEND/src/auth/jwt-auth.guard.ts`, `BACKEND/src/auth/api-key.guard.ts`, `FRONTEND/src/app/sistema.tsx`, `FRONTEND/src/app/(abas)/inicio.tsx`, `FRONTEND/src/app/_layout.tsx`, `FRONTEND/src/components/Confirmacao.tsx`, `FRONTEND/src/contexts/ToastContext.tsx` e `FRONTEND/src/utils/versao.ts`.
