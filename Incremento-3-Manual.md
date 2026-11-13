# Incremento 3 — Manual de utilização

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de manual de utilização. A referência é a homolog de 13/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

## Atores e limites

| Papel | Responsabilidade |
| --- | --- |
| Visitante ou usuário autenticado | Acesso limitado à própria conta e aos vínculos/participações descritos em cada caso. |

## Casos de uso

Os atores ficam fora da fronteira do sistema; cada elipse expressa um objetivo. As linhas representam associação, sem implicar herança entre os papéis. Os detalhes de entrada, pré-condição, resultado e exceções estão no formulário com o mesmo número.

![Casos de uso MAN, parte 1](https://raw.githubusercontent.com/wiki/Conecta-IFSP/DOCUMENTATION/assets/casos-man-1.svg)

| Caso | Objetivo | Ator | Requisito e sequência |
| --- | --- | --- | --- |
| UC-MAN-01 | Consultar e pesquisar ajuda | Visitante ou usuário autenticado | RF-MAN-01 / SD-MAN-01 |
| UC-MAN-02 | Abrir manual completo | Visitante ou usuário autenticado | RF-MAN-02 / SD-MAN-02 |

## Requisitos funcionais

Formulário conforme o slide 9 da revisão: Função, Descrição, Entradas, Origem, Saída, Destino, Ação, Pré-condição, Pós-condição e Efeitos colaterais. O ator consta em Origem. Rotas relativas são acrescentadas à URL configurada da API. Salvo os callbacks Google e OPTIONS, todas exigem X-API-Key. JWT e papéis por rota estão no catálogo ao fim da página.

### RF-MAN-01 — Consultar e pesquisar ajuda

| Campo | Especificação |
| --- | --- |
| Função | Consultar e pesquisar ajuda |
| Descrição | tópicos e perguntas filtrados com contagem; respostas em texto ou passos. Ajuda consultada sem chamada à API. |
| Entradas | busca textual e topico opcional na rota /ajuda. |
| Origem | Visitante ou usuário autenticado. TelaAjuda. |
| Saída | tópicos e perguntas filtrados com contagem; respostas em texto ou passos. |
| Destino | TelaAjuda; persistência somente quando descrita na Ação. |
| Ação | TelaAjuda lê TOPICOS_AJUDA embutido no aplicativo. filtrarTopicosAjuda() normaliza NFD, retira acentos, converte minúsculas e exige que todas as palavras estejam no conjunto título/pergunta/resposta. Busca vazia devolve todos. alternar(id, aberta) abre/fecha resposta; parametro topico rola à posição registrada e abre a primeira pergunta. Selo Responsável informa o papel, mas não oculta conteúdo dos demais usuários. |
| Pré-condição | Aplicativo aberto; login não obrigatório. |
| Pós-condição | Ajuda consultada sem chamada à API. |
| Efeitos colaterais | Funciona offline para conteúdo embutido. |

#### SD-MAN-01

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante ou usuário autenticado
    participant T as TelaAjuda
    participant S as buscaAjuda
    Note over U,T: Consultar e pesquisar ajuda
    T->>S: filtrarTopicosAjuda(TOPICOS_AJUDA, busca)
    Note over T,S: Busca local, sem API ou banco
    S-->>T: resultado ou erro
    Note over T: Ajuda consultada sem chamada à API.
```

### RF-MAN-02 — Abrir manual completo

| Campo | Especificação |
| --- | --- |
| Função | Abrir manual completo |
| Descrição | PDF publicado no GitHub aberto externamente. Manual disponível no navegador. |
| Entradas | URL_MANUAL_PDF embutida no aplicativo. |
| Origem | Visitante ou usuário autenticado. TelaAjuda. |
| Saída | PDF publicado no GitHub aberto externamente. |
| Destino | TelaAjuda; persistência somente quando descrita na Ação. |
| Ação | TelaAjuda mostra Ver manual completo (PDF) se URL_MANUAL_PDF não está vazia. Linking.openURL(URL_MANUAL_PDF) abre o navegador no arquivo versionado em DOCUMENTATION/main/4 - Incremento3/manual-de-utilizacao/manual-usuario/Manual-do-Usuario-Conecta.pdf. Não gera novo PDF nem salva no banco. |
| Pré-condição | URL configurada e aplicativo capaz de abrir links. |
| Pós-condição | Manual disponível no navegador. |
| Efeitos colaterais | Exige rede para buscar o arquivo não armazenado localmente. |

#### SD-MAN-02

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante ou usuário autenticado
    participant T as TelaAjuda
    participant S as Linking
    Note over U,T: Abrir manual completo
    T->>S: openURL(URL_MANUAL_PDF)
    Note over T,S: Abre arquivo externo no navegador, nenhuma gravação
    S-->>T: resultado ou erro
    Note over T: Manual disponível no navegador.
```

## Classes e componentes

O diagrama apresenta dependências de uso (seta tracejada). A composição dos subdocumentos e suas cardinalidades estão no modelo de dados. Telas React são componentes funcionais, não classes de domínio. As linhas de vida das sequências identificam componentes, módulos e instâncias das classes reais. A comunicação HTTP aparece como nota; a mensagem dirigida ao controller usa seu método TypeScript.

```mermaid
classDiagram
    class TelaAjuda {
        <<component>>
        alternar(perguntaId, aberta)
        voltar()
    }
    class TopicoAjuda {
        <<type>>
        string id
        string titulo
        PerguntaAjuda[] perguntas
    }
    class PerguntaAjuda {
        <<type>>
        string id
        string pergunta
        string perfil
    }
    TelaAjuda ..> TopicoAjuda : le
    TopicoAjuda "1" *-- "1..*" PerguntaAjuda : contem
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| TelaAjuda | Apresenta tópicos, controla expansão por alternar() e navegação por voltar(). |
| TopicoAjuda | Agrupa identificador, título e perguntas do manual embutido. |
| PerguntaAjuda | Define identificador, pergunta, resposta e indicação de perfil. |


`TopicoAjuda` e `PerguntaAjuda` são tipos TypeScript definidos em `src/constants/ajuda.ts`; não possuem coleção nem tabela persistente. `perfil` vale `todos` ou `responsavel`; `resposta` aceita texto ou lista somente leitura de textos. `id` é uma chave textual definida no código, sem incremento automático.

## Contratos e rotas

A pesquisa e a expansão usam dados locais. A abertura do PDF usa Linking.openURL(URL_MANUAL_PDF); não há endpoint próprio de Ajuda no backend.


## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
