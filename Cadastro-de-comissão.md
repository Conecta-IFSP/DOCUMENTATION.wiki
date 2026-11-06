# Cadastro de comissão

> Incremento 1 · Módulo COM · Documentação técnica e funcional

## Resumo

Abrange consulta, criação, edição, ativação e composição de comissões. A regra central é manter exatamente um responsável elegível em cada comissão.

## Escopo

- listar e consultar comissões permitidas;
- cadastrar e editar comissões;
- desativar e reativar sem apagar histórico;
- adicionar e remover membros;
- substituir o responsável atomicamente.

## Índice padronizado

|  Nº | Artefato                                                                            | Finalidade                                            |
| --: | ----------------------------------------------------------------------------------- | ----------------------------------------------------- |
|   1 | [Casos de uso](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Casos-de-Uso---Cadastro-de-comiss%C3%A3o)                              | Atores, resumo, fluxos e exceções.                    |
|   2 | [Requisitos funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-Funcionais---Cadastro-de-comiss%C3%A3o)         | Comportamentos verificáveis.                          |
|   3 | [Diagrama de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-de-Classes---Cadastro-de-comiss%C3%A3o)                | Estrutura de domínio e serviços.                      |
|   3 | [Dicionário de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-de-Classes---Cadastro-de-comiss%C3%A3o)      | Significado de classes, atributos e operações.        |
|   4 | [Diagrama relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-Relacional---Cadastro-de-comiss%C3%A3o)             | Visão lógica dos dados MongoDB.                       |
|   4 | [Dicionário relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-Relacional---Cadastro-de-comiss%C3%A3o)   | Campos, tipos, chaves e restrições.                   |
|   5 | [Requisitos não funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-N%C3%A3o-Funcionais---Cadastro-de-comiss%C3%A3o) | Critérios mensuráveis de qualidade.                   |
|   6 | [Diagramas de sequência](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagramas-de-Sequ%C3%AAncia---Cadastro-de-comiss%C3%A3o)          | Interação entre telas, controllers, services e banco. |
|   7 | [Testes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Testes---Cadastro-de-comiss%C3%A3o)                                       | Evidências e roteiro de verificação.                  |

## Rastreabilidade

`UC-COM-01..09 ↔ RF-COM-01..09 ↔ SD-COM-01..09 ↔ CT-COM`

## Base de conferência

FRONTEND `792fab4` e BACKEND `6f2ffc4`, conferidos em 23/10/2026.
