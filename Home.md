# Conecta+ — documentação do projeto

Este repositório reúne a especificação funcional, técnica e de testes do **Conecta+**, aplicação acadêmica para gestão de organizações, comissões e reuniões.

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
- [Relatório individual](Incremento-3-Relatorio-individual): reuniões com presença confirmada por período, vínculos atuais com organizações e comissões, e exportação em PDF e CSV.
- [Votação na reunião](Incremento-3-Votacao-na-reuniao): abertura e encerramento pelo presidente, que escolhe se a votação é fechada (ninguém vê quem votou em quê) ou aberta (todos veem depois do encerramento), voto único dos presentes numa opção, em branco ou nulo, e resultado.

## Licença

O Conecta+ é distribuído sob a licença MIT, com o aviso `Copyright (c) 2026 Equipe Conecta+`, no código e na documentação. O texto está em [LICENSE](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/LICENSE), e as licenças das bibliotecas e ferramentas usadas estão no [Catálogo de softwares e licenças](Catalogo-de-softwares-e-licencas).

## Repositórios relacionados

- [Frontend](https://github.com/Conecta-IFSP/FRONTEND)
- [Backend](https://github.com/Conecta-IFSP/BACKEND)
- [Organização no GitHub](https://github.com/Conecta-IFSP)

## Projeto acadêmico

Projeto desenvolvido no **Instituto Federal de São Paulo — IFSP**.
