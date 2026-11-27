# Conecta+ — documentação do sistema

A documentação está organizada por incremento e área funcional. Cada página de área reúne casos de uso, requisitos, classes, contratos e sequências; o modelo de dados e os critérios de qualidade são compartilhados para evitar definições diferentes do mesmo campo.

## Versão de referência

Revisão em 26/11/2026, baseada nas branches homolog do frontend/backend e main da documentação. Nesta data foram atualizadas a página de administração do sistema e o catálogo de endpoints; as demais páginas seguem a revisão de 13/11/2026 (FRONTEND 66806e4, BACKEND 08a5b3e).

| Repositório | Branch | Commit |
| --- | --- | --- |
| FRONTEND | homolog | [0e09f40](https://github.com/Conecta-IFSP/FRONTEND/commit/0e09f40) |
| BACKEND | homolog | [23ab910](https://github.com/Conecta-IFSP/BACKEND/commit/23ab910) |
| DOCUMENTATION | main | [50383b6](https://github.com/Conecta-IFSP/DOCUMENTATION/commit/50383b6cd1da8084a5a6ca88634dfa42df4b9d92) |

## Proposta e fundamentos

- [Proposta, arquitetura, versões, padrões, RNFs e catálogo de API](Fundamentos)

## Incremento 1

- [Contas e configurações](Incremento-1-Contas-e-configuracoes)
- [Organizações e vínculos](Incremento-1-Organizacoes)
- [Comissões e integrantes](Incremento-1-Comissoes)
- [Administração do sistema](Incremento-1-Sistema)

## Incremento 2

- [Reuniões, convites e presenças](Incremento-2-Reunioes-e-presencas)

## Incremento 3

- [Atas e aprovação](Incremento-3-Atas)
- [Votações](Incremento-3-Votacoes)
- [Relatório individual](Incremento-3-Relatorio-individual)
- [Notificações e presença por link](Incremento-3-Notificacoes-e-acesso)
- [Manual de utilização](Incremento-3-Manual)

## Referências compartilhadas

- [Diagramas de domínio e relacional; dicionários de todas as entidades](Modelo-de-dados)
- [Resultados, roteiros de teste e limitações conhecidas](Validacao-e-testes)

## Como ler os diagramas

Os diagramas de caso de uso usam atores, elipses e fronteira do sistema. Classes usam dependência tracejada e composição quando o objeto é parte do documento pai. Diagramas de sequência identificam métodos reais; requisições HTTP estão nas notas e contratos. O diagrama relacional é lógico: o armazenamento físico usa coleções e subdocumentos MongoDB.

## Organização e histórico

A edição consolida as antigas páginas por artefato em 14 páginas de conteúdo. A versão anterior permanece no histórico Git da Wiki. Os arquivos de proposta, PDF do manual e registros de teste publicados no repositório DOCUMENTATION permanecem preservados; os links desta Wiki apontam para commits específicos para manter a rastreabilidade.

## Materiais preservados no repositório

Os arquivos por incremento continuam disponíveis como registro de entrega. A especificação consolidada desta Wiki usa o código das revisões acima; testes históricos permanecem identificados pela origem.

- [1 - PropostaInicial](https://github.com/Conecta-IFSP/DOCUMENTATION/tree/50383b6cd1da8084a5a6ca88634dfa42df4b9d92/1%20-%20PropostaInicial)
- [2 - Incremento1](https://github.com/Conecta-IFSP/DOCUMENTATION/tree/50383b6cd1da8084a5a6ca88634dfa42df4b9d92/2%20-%20Incremento1)
- [3 - Incremento2](https://github.com/Conecta-IFSP/DOCUMENTATION/tree/50383b6cd1da8084a5a6ca88634dfa42df4b9d92/3%20-%20Incremento2)
- [4 - Incremento3](https://github.com/Conecta-IFSP/DOCUMENTATION/tree/50383b6cd1da8084a5a6ca88634dfa42df4b9d92/4%20-%20Incremento3)
