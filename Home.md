# Conecta+ — documentação do projeto

> **Documentação final de 27/11/2026**, igual ao repositório [DOCUMENTATION](https://github.com/Conecta-IFSP/DOCUMENTATION) (branch `main`, commit [`7a97635`](https://github.com/Conecta-IFSP/DOCUMENTATION/commit/7a97635)).

Este repositório reúne a especificação funcional, técnica e de testes do **Conecta+**, aplicação acadêmica para gestão de organizações, comissões e reuniões.

## Adendo: diagramas divididos em partes

Na revisão de 27/11/2026, os diagramas de classes e os diagramas de sequência do Incremento 1 e do Incremento 2 foram divididos em partes por causa do tamanho. Inteiros, eles ficavam com 11% a 60% do tamanho na largura da página e não dava para ler; em partes, cada um aparece com pelo menos 80% do tamanho. O conteúdo não mudou: toda classe, ligação, mensagem e nota continua no diagrama, numa das partes.

- **Diagramas de classes:** as partes seguem as camadas (telas, serviços do aplicativo, controller, serviço, schemas, models e bibliotecas). Uma classe detalhada em outra parte aparece só com o nome, e o texto abaixo da figura diz onde ela está.
- **Diagramas de sequência:** as partes seguem as camadas (no aplicativo, na API e nos dados), e os diagramas mais largos têm mais de uma parte na mesma camada. A numeração das mensagens continua de uma parte para a outra, e uma nota como "Mensagens 3 a 15 na parte 2" indica onde está o trecho que falta. Abaixo de cada parte, o texto "Ligação com as outras partes" diz quais mensagens ela tem, em que parte estão as outras e quais linhas de vida ligam as partes.

| Módulo | Diagrama de classes | Diagramas de sequência |
| --- | --- | --- |
| [Cadastro de usuário](Incremento-1-Cadastro-de-usuario) | [11 partes](Incremento-1-Cadastro-de-usuario-3-Diagrama-de-classes) | [4 SDs em 21 partes](Incremento-1-Cadastro-de-usuario-6-Diagramas-de-sequencia) |
| [Cadastro de organização](Incremento-1-Cadastro-de-organizacao) | [8 partes](Incremento-1-Cadastro-de-organizacao-3-Diagrama-de-classes) | [14 SDs em 47 partes](Incremento-1-Cadastro-de-organizacao-6-Diagramas-de-sequencia) |
| [Cadastro de comissão](Incremento-1-Cadastro-de-comissao) | [7 partes](Incremento-1-Cadastro-de-comissao-3-Diagrama-de-classes) | [9 SDs em 28 partes](Incremento-1-Cadastro-de-comissao-6-Diagramas-de-sequencia) |
| [Configurações de usuário](Incremento-1-Configuracoes-de-usuario) | [13 partes](Incremento-1-Configuracoes-de-usuario-3-Diagrama-de-classes) | [6 SDs em 25 partes](Incremento-1-Configuracoes-de-usuario-6-Diagramas-de-sequencia) |
| [Informações do sistema](Incremento-1-Informacoes-do-sistema) | [13 partes](Incremento-1-Informacoes-do-sistema-3-Diagrama-de-classes) | [5 SDs em 16 partes](Incremento-1-Informacoes-do-sistema-6-Diagramas-de-sequencia) |
| [Reuniões](Incremento-2-Reunioes) | [25 partes](Incremento-2-Reunioes-3-Diagrama-de-classes) | [19 SDs em 76 partes](Incremento-2-Reunioes-6-Diagramas-de-sequencia) |

Os diagramas do Incremento 3 (atas, votação, relatório individual e manual) não foram divididos.

## Base usada nesta revisão

| Repositório     | Referência auditada                                     |
| --------------- | --------------------------------------------------------- |
| `FRONTEND`      | branch `main`, versão de 27/11/2026                        |
| `BACKEND`       | branch `main`, versão de 27/11/2026                        |
| `DOCUMENTATION` | documentação publicada                                    |

Esta documentação descreve o comportamento implementado nessa base, conferido em 27/11/2026. Nos dois repositórios, a branch de trabalho e de entrega é a `main`. Alterações no código devem atualizar, na mesma entrega, os requisitos, diagramas, dicionários e testes afetados.

## Leitura recomendada

1. [Padrão da documentação](Padrao-da-documentacao): nomenclatura, conteúdo obrigatório e critérios de qualidade.
2. [Arquitetura e tecnologias](Arquitetura-e-tecnologias): componentes, segurança, bibliotecas e versões exatas.
3. [Catálogo da API e regras](Catalogo-da-API-e-regras): rotas, guards, corpos e regras de negócio de cada controller.
4. Documentos do incremento correspondente.
5. [Tratamento das avaliações](Tratamento-das-avaliacoes): o que foi feito para cada observação do professor e o que ainda falta.
6. [Catálogo de softwares e licenças](Catalogo-de-softwares-e-licencas): bibliotecas, serviços e ferramentas usados e suas licenças.

## Estrutura

```text
DOCUMENTATION/
├── README.md
├── PADRAO-DOCUMENTACAO.md
├── ARQUITETURA-E-TECNOLOGIAS.md
├── CATALOGO-API-E-REGRAS.md
├── CATALOGO-SOFTWARES-E-LICENCAS.md
├── TRATAMENTO-AVALIACAO.md
├── licencas/
├── 1 - Proposta Inicial/
├── 2 - Incremento 1/
│   ├── cadastro-usuario/
│   ├── cadastro-organizacao/
│   ├── cadastro-comissao/
│   ├── configuracoes-usuario/
│   └── informacao-sistemas/
├── 3 - Incremento 2/
│   └── reunioes/
└── 4 - Incremento 3/
    ├── atas/
    ├── manual-de-utilizacao/
    ├── relatorio-individual/
    └── votacao/
```

Cada módulo deve possuir: visão geral, casos de uso com o diagrama em SVG, requisitos funcionais, diagrama e dicionário de classes, diagrama e dicionário relacional, requisitos não funcionais, diagramas de sequência e testes.

### Proposta Inicial

- [Objetivos da proposta](Proposta-inicial-objetivos), com a situação na entrega final.
- [Pesquisa de mercado](Proposta-inicial-pesquisa-de-mercado): concorrentes e validação com o público.

### Incremento 1

- [Cadastro de comissão](Incremento-1-Cadastro-de-comissao)
- [Cadastro de organização](Incremento-1-Cadastro-de-organizacao)
- [Cadastro de usuário](Incremento-1-Cadastro-de-usuario)
- [Configurações de usuário](Incremento-1-Configuracoes-de-usuario)
- [Informações do sistema](Incremento-1-Informacoes-do-sistema)

Cada pasta do Incremento 1 contém os mesmos dez documentos e o SVG do diagrama de casos de uso, e segue o modelo definido em [Padrão da documentação](Padrao-da-documentacao).

### Incremento 2

- [Reuniões](Incremento-2-Reunioes): agendamento, edição e cancelamento, convites, entrada e saída (com saída automática no término), link de presença, correção de horários, lista de presença em PDF e anexos da pauta.

### Incremento 3

- [Atas de reunião](Incremento-3-Atas-de-reuniao): redação, envio com prazo, aprovação (automática no fim do prazo para quem não respondeu) e reprovação, versões e PDF.
- [Manual de utilização](Incremento-3-Manual-de-utilizacao): tela Ajuda com perguntas frequentes e manual completo em PDF.
- [Relatório individual](Incremento-3-Relatorio-individual): reuniões com presença confirmada por período, vínculos atuais com organizações e comissões, e exportação em PDF e CSV; na web, desde o FRONTEND `299afc2`, o PDF é gerado com jsPDF e baixado direto, sem janela de impressão.
- [Votação na reunião](Incremento-3-Votacao-na-reuniao): abertura e encerramento pelo presidente, que escolhe se a votação é fechada (ninguém vê quem votou em quê) ou aberta (todos veem depois do encerramento), voto único dos presentes numa opção, em branco ou nulo, e resultado.

## Licença

O Conecta+ é distribuído sob a licença MIT, com o aviso `Copyright (c) 2026 Equipe Conecta+`, no código e na documentação. O texto está em [LICENSE](https://github.com/Conecta-IFSP/DOCUMENTATION/blob/main/LICENSE), e as licenças das bibliotecas e ferramentas usadas estão no [Catálogo de softwares e licenças](Catalogo-de-softwares-e-licencas).

## Repositórios relacionados

- [Frontend](https://github.com/Conecta-IFSP/FRONTEND)
- [Backend](https://github.com/Conecta-IFSP/BACKEND)
- [Organização no GitHub](https://github.com/Conecta-IFSP)

## Projeto acadêmico

Projeto desenvolvido no **Instituto Federal de São Paulo — IFSP**.
