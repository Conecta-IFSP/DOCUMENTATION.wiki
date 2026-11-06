# Informações do sistema

> Incremento 1 · Módulo SIS · Documentação técnica e funcional

## Resumo

Abrange monitoramento do backend, relatórios administrativos, dados de demonstração e reset protegido do ambiente.

## Escopo

- consultar status do servidor e banco;
- consultar contagens consolidadas;
- criar dados controlados de teste;
- resetar dados operacionais, preservando administradores globais.

## Índice padronizado

|  Nº | Artefato                                                                              | Finalidade                                                 |
| --: | ------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
|   1 | [Casos de uso](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Casos-de-Uso---Informa%C3%A7%C3%B5es-do-sistema)                              | Atores, resumo, fluxos e exceções.                         |
|   2 | [Requisitos funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-Funcionais---Informa%C3%A7%C3%B5es-do-sistema)         | Comportamentos verificáveis.                               |
|   3 | [Diagrama de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-de-Classes---Informa%C3%A7%C3%B5es-do-sistema)                | Estrutura de controller e service.                         |
|   3 | [Dicionário de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-de-Classes---Informa%C3%A7%C3%B5es-do-sistema)      | Significado de classes, atributos e operações.             |
|   4 | [Diagrama relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-Relacional---Informa%C3%A7%C3%B5es-do-sistema)             | Coleções consultadas e removidas.                          |
|   4 | [Dicionário relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-Relacional---Informa%C3%A7%C3%B5es-do-sistema)   | Dados agregados e efeito do reset.                         |
|   5 | [Requisitos não funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-N%C3%A3o-Funcionais---Informa%C3%A7%C3%B5es-do-sistema) | Critérios mensuráveis de qualidade.                        |
|   6 | [Diagramas de sequência](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagramas-de-Sequ%C3%AAncia---Informa%C3%A7%C3%B5es-do-sistema)          | Interação entre tela, guards, controller, service e banco. |
|   7 | [Testes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Testes---Informa%C3%A7%C3%B5es-do-sistema)                                       | Evidências e roteiro de verificação.                       |

## Rastreabilidade

`UC-SIS-01..04 ↔ RF-SIS-01..04 ↔ SD-SIS-01..04 ↔ CT-SIS`

## Base de conferência

FRONTEND `792fab4` e BACKEND `6f2ffc4`, conferidos em 23/10/2026.
