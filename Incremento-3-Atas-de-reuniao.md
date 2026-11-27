# Atas de reunião

> Padrão da disciplina · Módulo ATA · Incremento 3 · Revisado em 27/11/2026

## Resumo

Depois que a reunião termina, o presidente da comissão escreve a ata e a envia aos participantes que tiveram presença confirmada. Cada um deles aprova ou reprova o texto até o prazo escolhido no envio; quem não responde até lá aprova automaticamente. A ata só fica aprovada quando todos os presentes aprovam; nesse momento ela recebe um número na comissão, por exemplo "Ata nº 2/2026", e pode ser baixada em PDF. Uma reprovação devolve a ata ao presidente, que a corrige numa nova versão. A versão reprovada fica guardada como cancelada.

## Escopo

- escrever e salvar o rascunho da ata;
- enviar a ata para aprovação, com prazo de resposta;
- aprovar automaticamente, no fim do prazo, por quem não respondeu;
- aprovar a ata, com confirmação pela biometria ou PIN do aparelho;
- reprovar a ata, com confirmação pela biometria ou PIN do aparelho, apontando um parágrafo e uma justificativa, ambos opcionais;
- criar uma nova versão a partir da ata reprovada;
- consultar a ata, as mudanças entre versões e as versões anteriores;
- ver na tela inicial as atas que esperam uma ação do usuário;
- gerar o PDF da ata aprovada.

Ficam fora deste módulo o agendamento, os convites e a presença, que estão em [Reuniões](Incremento-2-Reunioes). A presença confirmada é a entrada deste módulo: ela define quem aprova a ata.

## Atores

| Ator                   | Quem é no sistema                                                                                      | O que faz neste módulo                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| Participante da reunião | Usuário que está na lista de participantes da reunião, com ou sem presença.                            | Consulta a ata, vê suas pendências e baixa o PDF da ata aprovada.            |
| Participante presente  | Participante cuja presença ficou `CONFIRMADA`. É uma especialização do participante da reunião.         | Aprova ou reprova a ata enviada.                                             |
| Presidente da comissão | Membro da comissão com papel `RESPONSAVEL`. É uma especialização do participante da reunião.            | Escreve, salva e envia a ata; cria a nova versão quando ela é reprovada.     |

O presidente que esteve presente também é um participante presente: ao enviar a ata, a aprovação dele já é registrada.

## Índice padronizado

|  Nº | Artefato                                                               | Finalidade                                              |
| --: | ---------------------------------------------------------------------- | ------------------------------------------------------- |
|   1 | [Casos de uso](Incremento-3-Atas-de-reuniao-1-Casos-de-uso)                              | Diagrama, atores e requisitos de usuário.               |
|   2 | [Requisitos funcionais](Incremento-3-Atas-de-reuniao-2-Requisitos-funcionais)         | Cada caso de uso no formulário padrão.                  |
|   3 | [Diagrama de classes](Incremento-3-Atas-de-reuniao-3-Diagrama-de-classes)                | Telas, API, serviço e modelo envolvidos.                |
|   3 | [Dicionário de classes](Incremento-3-Atas-de-reuniao-3-Dicionario-de-classes)      | Atributos, tipos e operações de cada classe.            |
|   4 | [Diagrama relacional](Incremento-3-Atas-de-reuniao-4-Diagrama-relacional)             | Visão lógica dos dados da ata no MongoDB.               |
|   4 | [Dicionário relacional](Incremento-3-Atas-de-reuniao-4-Dicionario-relacional)   | Campo a campo: tipo, nulo, chaves e geração de valores. |
|   5 | [Requisitos não funcionais](Incremento-3-Atas-de-reuniao-5-Requisitos-nao-funcionais) | Critérios de qualidade com medida e verificação.        |
|   6 | [Diagramas de sequência](Incremento-3-Atas-de-reuniao-6-Diagramas-de-sequencia)          | Mensagens entre tela, API, serviço e banco.             |
|   7 | [Testes](Incremento-3-Atas-de-reuniao-7-Testes)                                       | Testes automatizados e roteiros executados.             |

## Rastreabilidade

| Caso de uso | Requisito  | Sequência  | Testes                        |
| ----------- | ---------- | ---------- | ----------------------------- |
| UC-ATA-01   | RF-ATA-01  | SD-ATA-01  | CT-ATA-01, CT-ATA-02, CT-ATA-03, CT-ATA-11, CT-ATA-13, CT-ATA-14 |
| UC-ATA-02   | RF-ATA-02  | SD-ATA-02  | CT-ATA-04, CT-ATA-10, CT-ATA-13, CT-ATA-14, CT-ATA-32 |
| UC-ATA-03   | RF-ATA-03  | SD-ATA-03  | CT-ATA-05, CT-ATA-07, CT-ATA-13, CT-ATA-15, CT-ATA-17, CT-ATA-27, CT-ATA-28, CT-ATA-29, CT-ATA-32 |
| UC-ATA-04   | RF-ATA-04  | SD-ATA-04  | CT-ATA-06, CT-ATA-07, CT-ATA-10, CT-ATA-13, CT-ATA-15, CT-ATA-18, CT-ATA-24, CT-ATA-25, CT-ATA-28 |
| UC-ATA-05   | RF-ATA-05  | SD-ATA-05  | CT-ATA-08, CT-ATA-13, CT-ATA-16 |
| UC-ATA-06   | RF-ATA-06  | SD-ATA-06  | CT-ATA-16, CT-ATA-19, CT-ATA-21, CT-ATA-29 |
| UC-ATA-07   | RF-ATA-07  | SD-ATA-07  | CT-ATA-09, CT-ATA-15          |
| UC-ATA-08   | RF-ATA-08  | SD-ATA-08  | CT-ATA-22, CT-ATA-23, CT-ATA-26, CT-ATA-29, CT-ATA-30, CT-ATA-31 |

## Base de conferência

BACKEND e FRONTEND na branch `homolog`, conferidos em 27/11/2026: backend no commit `6e0d3f5`, que sobre o `d1f1aeb` só acrescenta variáveis ao `.env.example`, e frontend no commit `4f53a25`, nas branches `main` e `homolog`. Desde a conferência anterior (backend `caca2d2`, frontend `4f03c20`), a única mudança que afeta as atas é a entrega do PDF em `FRONTEND/src/services/pdf.ts`: no frontend `795d49b`, a função `nomearPdf` passou a renomear o PDF para "Ata nº N-AAAA.pdf" com `move`, que no Android falhava com "Missing 'READ' permission"; no `db5b2fe`, `nomearPdf` foi removida, e o PDF gerado pelo `Print.printToFileAsync` passou a ser compartilhado direto, sem renomear nem mover (RF-ATA-08); as demais mudanças do período são da votação, das Informações do Sistema e da confirmação de identidade na entrada e no nome do perfil. Os arquivos principais são `BACKEND/src/reunioes/reunioes.service.ts`, `BACKEND/src/reunioes/reunioes.controller.ts`, `BACKEND/src/reunioes/dto/ata.dto.ts`, `BACKEND/src/reunioes/schemas/reuniao.schema.ts`, `BACKEND/src/reunioes/schemas/contador.schema.ts`, `BACKEND/src/reunioes/atas-presencas.spec.ts`, `BACKEND/src/presencas/presencas.service.ts` (só o fechamento das presenças depois do envio), `FRONTEND/src/app/reunioes/registros.tsx`, `FRONTEND/src/app/reunioes/[id].tsx` (só o cartão "Ata"), `FRONTEND/src/app/(abas)/inicio.tsx`, `FRONTEND/src/services/pdfAta.ts`, `FRONTEND/src/services/pdf.ts`, `FRONTEND/src/services/autenticacao-local.ts`, `FRONTEND/src/utils/reunioes.ts` e `FRONTEND/src/utils/diferenca.ts`.
