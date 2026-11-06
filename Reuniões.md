# Reuniões

> Incremento 2 · Módulo REU · Documentação técnica e funcional

## Resumo

Abrange agendamento, agenda, convites, presença, lista de presença e ata versionada. As regras centrais restringem o agendamento ao responsável da comissão, protegem operações concorrentes e exigem aprovação da ata pelos participantes com presença confirmada.

## Escopo

- agendar, consultar, visualizar e cancelar reuniões;
- responder convites e registrar entrada e saída;
- confirmar ou recusar registros de presença;
- gerar e compartilhar a lista de presença;
- salvar, publicar e aprovar uma ata versionada.

## Índice padronizado

|  Nº | Artefato                                                                   | Finalidade                                          |
| --: | -------------------------------------------------------------------------- | --------------------------------------------------- |
|   1 | [Casos de uso](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Casos-de-Uso---Reuni%C3%B5es)                              | Atores, resumo, fluxos e exceções.                  |
|   2 | [Requisitos funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-Funcionais---Reuni%C3%B5es)         | Comportamentos verificáveis.                        |
|   3 | [Diagrama de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-de-Classes---Reuni%C3%B5es)                | Estrutura de domínio, serviços e telas.             |
|   3 | [Dicionário de classes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-de-Classes---Reuni%C3%B5es)      | Significado de classes, atributos e operações.      |
|   4 | [Diagrama relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagrama-Relacional---Reuni%C3%B5es)             | Visão lógica dos documentos MongoDB.                |
|   4 | [Dicionário relacional](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Dicion%C3%A1rio-Relacional---Reuni%C3%B5es)   | Campos, tipos, chaves e restrições.                 |
|   5 | [Requisitos não funcionais](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Requisitos-N%C3%A3o-Funcionais---Reuni%C3%B5es) | Critérios mensuráveis de qualidade.                 |
|   6 | [Diagramas de sequência](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Diagramas-de-Sequ%C3%AAncia---Reuni%C3%B5es)          | Interação entre telas, controller, service e banco. |
|   7 | [Testes](https://github.com/Conecta-IFSP/DOCUMENTATION/wiki/Testes---Reuni%C3%B5es)                                       | Evidências e roteiro de verificação.                |

## Rastreabilidade

`UC-REU-01..12 ↔ RF-REU-01..12 ↔ SD-REU-01..12 ↔ CT-REU`

## Base de conferência

FRONTEND `792fab4` e BACKEND `6f2ffc4`, conferidos em 23/10/2026.
