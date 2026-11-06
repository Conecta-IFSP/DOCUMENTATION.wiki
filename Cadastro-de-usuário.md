# Cadastro de usuário

> Incremento 1 · Módulo USR · Documentação técnica e funcional

## Resumo

Abrange cadastro local com confirmação de e-mail, login local/Google e participação do usuário em organizações por código, convite ou aprovação.

## Escopo

- cadastrar e confirmar conta local;
- autenticar por senha ou Google;
- solicitar entrada ou responder convite;
- convidar, analisar, promover, rebaixar e remover membros.

## Índice padronizado

|  Nº | Artefato                                                                           | Finalidade                                                 |
| --: | ---------------------------------------------------------------------------------- | ---------------------------------------------------------- |
|   1 | [Casos de uso](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Casos-de-Uso---Cadastro-de-usu%C3%A1rio)                              | Atores, resumo, fluxos e exceções.                         |
|   2 | [Requisitos funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-Funcionais---Cadastro-de-usu%C3%A1rio)         | Comportamentos verificáveis.                               |
|   3 | [Diagrama de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-de-Classes---Cadastro-de-usu%C3%A1rio)                | Estrutura de domínio e serviços.                           |
|   3 | [Dicionário de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-de-Classes---Cadastro-de-usu%C3%A1rio)      | Significado de classes, atributos e operações.             |
|   4 | [Diagrama relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-Relacional---Cadastro-de-usu%C3%A1rio)             | Visão lógica dos dados MongoDB.                            |
|   4 | [Dicionário relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-Relacional---Cadastro-de-usu%C3%A1rio)   | Campos, tipos, chaves e restrições.                        |
|   5 | [Requisitos não funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-N%C3%A3o-Funcionais---Cadastro-de-usu%C3%A1rio) | Critérios mensuráveis de qualidade.                        |
|   6 | [Diagramas de sequência](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagramas-de-Sequ%C3%AAncia---Cadastro-de-usu%C3%A1rio)          | Interação entre telas, controllers, services e provedores. |
|   7 | [Testes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Testes---Cadastro-de-usu%C3%A1rio)                                       | Evidências e roteiro de verificação.                       |

## Rastreabilidade

`UC-USR-01..09 ↔ RF-USR-01..07 ↔ SD-USR-01..07 ↔ CT-USR`

## Base de conferência

FRONTEND `792fab4` e BACKEND `6f2ffc4`, conferidos em 23/10/2026.
