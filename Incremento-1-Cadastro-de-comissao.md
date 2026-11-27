# Cadastro de comissão

> Padrão da disciplina · Módulo COM · Incremento 1 · Revisado em 27/11/2026

## Resumo

Uma comissão é um grupo de trabalho dentro de uma organização aprovada. Ela tem uma equipe de integrantes e exatamente um responsável. O administrador da organização cria a comissão já escolhendo o responsável, altera o nome e a descrição, desativa e reativa a comissão sem apagar nada, adiciona e remove integrantes e troca o responsável numa única operação, que promove o novo e deixa o anterior como membro. Os demais membros da organização veem apenas as comissões de que fazem parte. A tela da comissão é dividida em duas abas, **Reuniões** e **Equipe**, e as ações de gerência ficam em folhas que abrem por cima dela.

## Escopo

- listar as comissões de uma organização, com busca pelo nome e filtro por situação;
- consultar uma comissão, com as abas Reuniões e Equipe;
- cadastrar a comissão com o seu responsável;
- editar o nome e a descrição;
- desativar e reativar a comissão, sem apagar a equipe;
- adicionar integrante;
- substituir o responsável;
- remover integrante.

Ficam fora deste módulo o cadastro da organização e o vínculo das pessoas com ela, em [Cadastro de organização](Incremento-1-Cadastro-de-organizacao), e o agendamento das reuniões que aparecem na aba Reuniões, em [Reuniões](Incremento-2-Reunioes). O vínculo aprovado com a organização é a entrada deste módulo: só quem tem esse vínculo pode entrar numa comissão.

## Atores

| Ator                         | Quem é no sistema                                                                                | O que faz neste módulo                                                                                                                   |
| ---------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Membro da organização        | Usuário comum com vínculo `APROVADO` numa organização `APROVADA`, com papel `MEMBRO` ou `ADMIN`. | Lista e consulta as comissões de cuja equipe faz parte.                                                                                  |
| Administrador da organização | Membro com papel `ADMIN` e vínculo `APROVADO`. É uma especialização do membro da organização.     | Vê todas as comissões da organização; cadastra, edita, desativa e reativa comissões; adiciona e remove integrantes; troca o responsável. |

O responsável da comissão não tem ação própria neste módulo: ele consulta a comissão como qualquer integrante. O papel de responsável é o que lhe permite agendar reuniões, escrever a ata e abrir e encerrar votações, nos módulos REU, ATA e VOT. O administrador do sistema (`ADMIN_SISTEMA`) não usa este módulo: todas as rotas de comissões recusam essa conta.

## Índice padronizado

|  Nº | Artefato                                                                            | Finalidade                                              |
| --: | ----------------------------------------------------------------------------------- | ------------------------------------------------------- |
|   1 | [Casos de uso](Incremento-1-Cadastro-de-comissao-1-Casos-de-uso)                              | Diagrama, atores e requisitos de usuário.               |
|   2 | [Requisitos funcionais](Incremento-1-Cadastro-de-comissao-2-Requisitos-funcionais)         | Cada caso de uso no formulário padrão.                  |
|   3 | [Diagrama de classes](Incremento-1-Cadastro-de-comissao-3-Diagrama-de-classes)                | Telas, API, serviço e modelos envolvidos.               |
|   3 | [Dicionário de classes](Incremento-1-Cadastro-de-comissao-3-Dicionario-de-classes)      | Atributos, tipos e operações de cada classe.            |
|   4 | [Diagrama relacional](Incremento-1-Cadastro-de-comissao-4-Diagrama-relacional)             | Visão lógica dos dados da comissão no MongoDB.          |
|   4 | [Dicionário relacional](Incremento-1-Cadastro-de-comissao-4-Dicionario-relacional)   | Campo a campo: tipo, nulo, chaves e geração de valores. |
|   5 | [Requisitos não funcionais](Incremento-1-Cadastro-de-comissao-5-Requisitos-nao-funcionais) | Critérios de qualidade com medida e verificação.        |
|   6 | [Diagramas de sequência](Incremento-1-Cadastro-de-comissao-6-Diagramas-de-sequencia)          | Mensagens entre tela, API, serviço e banco.             |
|   7 | [Testes](Incremento-1-Cadastro-de-comissao-7-Testes)                                       | Testes automatizados e roteiros executados.             |

## Rastreabilidade

| Caso de uso | Requisito | Sequência | Testes                                                                                 |
| ----------- | --------- | --------- | -------------------------------------------------------------------------------------- |
| UC-COM-01   | RF-COM-01 | SD-COM-01 | CT-COM-01, CT-COM-07, CT-COM-08, CT-COM-09, CT-COM-10                                  |
| UC-COM-02   | RF-COM-02 | SD-COM-02 | CT-COM-01, CT-COM-10, CT-COM-11, CT-COM-12, CT-COM-13, CT-COM-27, CT-COM-31            |
| UC-COM-03   | RF-COM-03 | SD-COM-03 | CT-COM-02, CT-COM-14, CT-COM-15, CT-COM-16, CT-COM-17, CT-COM-33            |
| UC-COM-04   | RF-COM-04 | SD-COM-04 | CT-COM-03, CT-COM-13, CT-COM-17                                                        |
| UC-COM-05   | RF-COM-05 | SD-COM-05 | CT-COM-03, CT-COM-13, CT-COM-18, CT-COM-34                                             |
| UC-COM-06   | RF-COM-06 | SD-COM-06 | CT-COM-03, CT-COM-18, CT-COM-19                                                        |
| UC-COM-07   | RF-COM-07 | SD-COM-07 | CT-COM-04, CT-COM-13, CT-COM-20, CT-COM-21, CT-COM-22, CT-COM-26            |
| UC-COM-08   | RF-COM-08 | SD-COM-08 | CT-COM-05, CT-COM-13, CT-COM-19, CT-COM-23, CT-COM-24, CT-COM-31            |
| UC-COM-09   | RF-COM-09 | SD-COM-09 | CT-COM-06, CT-COM-13, CT-COM-22, CT-COM-25, CT-COM-26, CT-COM-27            |

CT-COM-28 verifica o acesso às rotas (RNF-COM-01); CT-COM-29 verifica a rota auxiliar `GET /comissoes/minhas/:organizacaoId`, que o aplicativo não usa; CT-COM-31, executado em parte em 27/11/2026, cobre também a confirmação, a tela de celular e a portabilidade (RNF-COM-05, RNF-COM-07 e RNF-COM-08); CT-COM-32 é a repetição dos roteiros em iOS, pendente. CT-COM-30, o script com MongoDB real, foi descontinuado e substituído por CT-COM-07 a CT-COM-27.

## Base de conferência

BACKEND e FRONTEND conferidos em 27/11/2026 na branch `main`; os arquivos do módulo não têm alterações locais. Das mudanças de 27/11/2026, as variáveis `TEST_USERS_PASSWORD` e `TEST_USER_*` do `.env.example` do backend são do módulo SIS. No frontend, as correções do João trocam na `FolhaInferior` o `KeyboardAvoidingView` do React Native pelo do `react-native-keyboard-controller`, com `behavior="padding"` no Android e no iOS; neste módulo, só a folha de escolha de pessoa (`SeletorPessoaComissao`) acompanha o teclado, e a documentação do módulo não descreve esse ajuste. As demais mudanças do dia (o desbloqueio da sessão salva, a tela da reunião, a entrega do PDF, a votação e o cartão de "Suas organizações") ficam fora deste módulo; o diagrama de classes, o dicionário de classes e as sequências foram revistos sobre essa versão e não mudam. Os arquivos principais são `BACKEND/src/comissoes/comissoes.controller.ts`, `BACKEND/src/comissoes/comissoes.service.ts`, `BACKEND/src/comissoes/schemas/comissao.schema.ts`, os DTOs em `BACKEND/src/comissoes/dto/`, `FRONTEND/src/app/comissoes/nova.tsx`, `FRONTEND/src/app/comissoes/[id].tsx`, a aba Comissões de `FRONTEND/src/app/(abas)/organizacao.tsx`, `FRONTEND/src/components/SeletorPessoaComissao.tsx` e `FRONTEND/src/utils/validacao.ts`; as alterações feitas por outros módulos foram conferidas em `BACKEND/src/organizacoes/organizacoes.service.ts`, `BACKEND/src/sistema/sistema.service.ts`, `BACKEND/src/reunioes/reunioes.service.ts` e `BACKEND/src/presencas/presencas.service.ts`.
