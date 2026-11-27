# Incremento 3 — Manual de utilização

[Início](Home) · [Arquitetura e padrão](Fundamentos) · [Modelo e dicionário de dados](Modelo-de-dados) · [Testes e limitações](Validacao-e-testes)

Esta página reúne os casos de uso, requisitos funcionais, contratos, classes e sequências de manual de utilização. A referência é a homolog de 26/11/2026 identificada na página inicial. Os requisitos descrevem o comportamento dessa revisão, inclusive as condições de recusa.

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
| Descrição | Manual do usuário em PDF exibido dentro do aplicativo, sem rede. Manual exibido página a página. |
| Entradas | Arquivos assets/manual/manual.pdf, assets/pdfjs/pdf.min.js.txt e assets/pdfjs/pdf.worker.min.js.txt (PDF.js 3.11.174) empacotados no aplicativo; cor de fundo do tema ativo. |
| Origem | Visitante ou usuário autenticado. TelaAjuda e TelaManual. |
| Saída | Páginas do manual exibidas como imagens em uma WebView, com o indicador "Carregando página N de T"; em falha, mensagem de erro e botão Tentar de novo. |
| Destino | TelaManual; persistência somente em memória, conforme a Ação. |
| Ação | TelaAjuda mostra Ver manual completo (PDF); router.push('/manual') abre TelaManual, rota fora dos grupos protegidos que abre com ou sem login e exibe o componente ManualPdf. Na primeira abertura, prepararConteudo() lê o PDF e os dois arquivos do PDF.js com expo-asset e expo-file-system (as extensões pdf e txt estão registradas em metro.config.js) e monta um único HTML com o PDF em base64 e os scripts embutidos; o HTML fica em cache em memória por cor de fundo, então as aberturas seguintes não releem os arquivos. A WebView (react-native-webview) carrega o HTML por source html; a constante CARREGAR_POR_ARQUIVO=true grava o HTML em Paths.cache e carrega por uri, alternativa prevista para WebViews que mostrem tela branca com HTML grande. Dentro da WebView, o PDF.js desenha cada página em um único canvas reaproveitado e a converte em imagem JPEG (qualidade 0,85) para limitar o uso de memória, e informa o andamento por postMessage (progresso, pronto ou erro). O worker do PDF.js é criado a partir de um Blob; se não responder em 3 s, o PDF.js passa a rodar na thread principal. Um vigia de 30 s, renovado a cada página, reporta erro por travamento (não conta o tempo com o aplicativo em segundo plano). Em erro, TelaManual mostra "Não foi possível abrir o manual. Tente de novo; se continuar, consulte as perguntas da Ajuda." e o botão Tentar de novo, que remonta o visualizador e relê os arquivos. Não usa rede, API nem banco. |
| Pré-condição | Aplicativo instalado com o manual e o PDF.js empacotados; login e rede não obrigatórios. |
| Pós-condição | Manual exibido no aplicativo. |
| Efeitos colaterais | Não exige rede. A primeira abertura é mais lenta, pela leitura dos arquivos e montagem do HTML; depois disso o HTML permanece em memória até o aplicativo ser fechado. |

#### SD-MAN-02

```mermaid
sequenceDiagram
    autonumber
    actor U as Visitante ou usuário autenticado
    participant T as TelaAjuda
    participant M as TelaManual
    participant V as ManualPdf
    participant W as WebView com PDF.js
    Note over U,T: Abrir manual completo
    U->>T: toca em Ver manual completo (PDF)
    T->>M: router.push("/manual")
    M->>V: exibe ManualPdf
    V->>V: obterConteudo(corFundo)
    Note over V: Lê o PDF e o PDF.js dos arquivos empacotados, sem rede
    V->>W: carrega o HTML com o PDF em base64
    loop para cada página
        W->>W: renderiza no canvas e converte em imagem
        W-->>V: postMessage progresso (pagina, total)
    end
    alt manual exibido
        W-->>V: postMessage pronto (total)
        Note over V: Manual exibido no aplicativo.
    else falha ou tempo esgotado
        W-->>V: postMessage erro (detalhe)
        V-->>U: mensagem de erro e botão Tentar de novo
    end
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
    class TelaManual {
        <<component>>
    }
    class ManualPdf {
        <<component>>
        obterConteudo(corFundo)
        aoTentarDeNovo()
    }
    TelaAjuda ..> TopicoAjuda : le
    TelaAjuda ..> TelaManual : abre pela rota /manual
    TelaManual ..> ManualPdf : exibe
    TopicoAjuda "1" *-- "1..*" PerguntaAjuda : contem
```

| Classe/componente | Responsabilidade e operações |
| --- | --- |
| TelaAjuda | Apresenta tópicos, controla expansão por alternar() e navegação por voltar(). |
| TopicoAjuda | Agrupa identificador, título e perguntas do manual embutido. |
| PerguntaAjuda | Define identificador, pergunta, resposta e indicação de perfil. |
| TelaManual | Tela "Manual de utilização" (rota /manual), aberta com ou sem login; contém o ManualPdf. |
| ManualPdf | Monta o HTML com o PDF e o PDF.js (obterConteudo), controla a WebView, recebe as mensagens de progresso, pronto e erro, e oferece Tentar de novo. |


`TopicoAjuda` e `PerguntaAjuda` são tipos TypeScript definidos em `src/constants/ajuda.ts`; não possuem coleção nem tabela persistente. `perfil` vale `todos` ou `responsavel`; `resposta` aceita texto ou lista somente leitura de textos. `id` é uma chave textual definida no código, sem incremento automático.

## Contratos e rotas

A pesquisa e a expansão usam dados locais. A abertura do manual usa a rota local /manual (TelaManual) e arquivos empacotados no aplicativo; não há endpoint próprio de Ajuda ou de manual no backend, nem chamada de rede.


## Qualidade e verificação

Os requisitos não funcionais comuns, com IDs únicos e critérios de aceitação, estão em [Fundamentos — requisitos não funcionais](Fundamentos). Os cenários, resultados executados e limitações deste módulo estão em [Validação e testes](Validacao-e-testes). As regras de permissão e validação de entrada acima são requisitos funcionais e não são renumeradas como RNFs.
