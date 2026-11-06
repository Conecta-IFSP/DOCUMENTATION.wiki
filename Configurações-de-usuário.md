# Configurações de usuário

> Incremento 1 · Módulo CFG · Documentação técnica e funcional

## Resumo

Abrange perfil, troca confirmada de e-mail, troca e recuperação de senha, tema e saída da sessão. A recuperação usa código digitado no app e funciona no Expo Go sem link `localhost`.

## Escopo

- alterar nome do perfil;
- trocar e-mail por confirmação;
- trocar ou recuperar senha;
- escolher tema com rollback em falha;
- encerrar a sessão local.

## Índice padronizado

|  Nº | Artefato                                                                                | Finalidade                                     |
| --: | --------------------------------------------------------------------------------------- | ---------------------------------------------- |
|   1 | [Casos de uso](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Casos-de-Uso---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)                              | Atores, resumo, fluxos e exceções.             |
|   2 | [Requisitos funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-Funcionais---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)         | Comportamentos verificáveis.                   |
|   3 | [Diagrama de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-de-Classes---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)                | Estrutura de telas, contextos e services.      |
|   3 | [Dicionário de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-de-Classes---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)      | Significado de classes, atributos e operações. |
|   4 | [Diagrama relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-Relacional---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)             | Visão lógica dos dados MongoDB.                |
|   4 | [Dicionário relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-Relacional---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)   | Campos, tipos, chaves e restrições.            |
|   5 | [Requisitos não funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-N%C3%A3o-Funcionais---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio) | Critérios mensuráveis de qualidade.            |
|   6 | [Diagramas de sequência](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagramas-de-Sequ%C3%AAncia---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)          | Interação entre telas, contexts, API e e-mail. |
|   7 | [Testes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Testes---Configura%C3%A7%C3%B5es-de-usu%C3%A1rio)                                       | Evidências e roteiro de verificação.           |

## Rastreabilidade

`UC-CFG-01..06 ↔ RF-CFG-01..06 ↔ SD-CFG-01..06 ↔ CT-CFG`

## Base de conferência

FRONTEND `792fab4` e BACKEND `6f2ffc4`, conferidos em 23/10/2026.
