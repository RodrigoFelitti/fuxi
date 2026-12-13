# Contexto do projeto

## O que é

Ferramenta pessoal de estudo de vocabulário chinês com repetição espaçada.
Uso local, uma pessoa só, sem serviço rodando em segundo plano.

Objetivo de quem usa: aprender a ler e reconhecer chinês, seguindo o HSK 3.0,
começando pelo nível 1.

Este projeto existe tanto para ser usado quanto para aprender TypeScript e
Node.js no backend. O foco é o backend. O frontend é secundário.

Construir parte por parte, entendendo cada uma antes de passar para a próxima.
Não criar abstração antes de a variação existir de verdade.

## Decidido

### Domínio

- A unidade de estudo é a **palavra**, não o caractere.
- Os caracteres que compõem a palavra aparecem no cartão como informação,
  nunca como item agendado.
- A decomposição tem **um nível só**. A palavra mostra seus caracteres; um
  caractere mostrado como componente não é decomposto em radicais.
- A chave de uma palavra é o próprio hanzi.

### Mecânica do cartão

Frente: só a palavra.

Um botão revela o verso, que é dividido em duas partes.

Acima da divisória, o que está sendo testado:

- pinyin
- significado

Abaixo da divisória, material de consulta:

- ordem de traços
- composição em caracteres
- frase de exemplo

Dois botões de avaliação: "Não Lembrei" e "Lembrei".

Clicar em um deles não avança o cartão e não grava nada: é estado da tela e
pode ser trocado. Um botão "Próximo" persiste a nota e avança. Uma escrita
por cartão.

### Fontes de dados

| Para quê                                             | Fonte            |
| ---------------------------------------------------- | ---------------- |
| Palavras do HSK 3.0, com pinyin, significado e nível | lista do HSK 3.0 |
| Significado e pinyin de cada caractere componente    | CC-CEDICT        |
| Ordem de traços                                      | Make Me a Hanzi  |
| Frases de exemplo                                    | Tatoeba          |

Nenhuma delas é API. São arquivos estáticos publicados por terceiros, cada um
no seu próprio formato.

Licenças a registrar no README: CC-CEDICT é CC BY-SA 4.0; os dados de traço do
Make Me a Hanzi derivam de fontes Arphic e seguem a Arphic Public License; as
frases do Tatoeba são CC BY 2.0 FR.

### Importadores

- São **três pipelines independentes**, cada um com sua própria saída:
  palavras, frases, ilustrações.
- Cada um pode rodar, falhar e ser reimportado sozinho.
- Eles não são intercambiáveis: fazem coisas
  diferentes e rodam todos, não um no lugar do outro. Devem ser escritos como
  três coisas simples e separadas. Se depois aparecer duplicação real entre
  eles, aí sim extrair o que for comum.
- Rodam quando a pessoa manda, ao adicionar conteúdo, não na subida do app.
- O app nunca sabe de onde o dado veio. Ele conhece só o formato do projeto.

### Catálogo de palavras

- Um arquivo JSON **por nível do HSK**.
- Fora do versionamento. É artefato derivado e pode ser regerado.
- Indexado pelo hanzi.
- Campos de um registro: hanzi, pinyin, significado, e a lista de caracteres
  componentes com significado e pinyin de cada um.

### Ilustrações de traços

- Um arquivo SVG **por caractere**, nomeado com o próprio hanzi (`好.svg`).
- Formato: tirinha progressiva. Cada quadro acrescenta um traço; o traço novo
  aparece escuro e os anteriores em cinza.
- Um ponto marca onde cada traço começa, derivado das medianas do
  Make Me a Hanzi.

### Frases de exemplo

- Vêm do Tatoeba.
- O filtro aceita palavras desconhecidas, desde que sejam anotadas.
- Para saber quais palavras existem numa frase é preciso segmentar o texto,
  porque chinês não separa palavras com espaço.
- A segmentação usa **biblioteca pronta**, não implementação própria:
  segmentação errada não gera erro visível, gera anotação errada em silêncio.
- A biblioteca fica atrás de uma interface do projeto, para poder ser trocada.

### Agendamento

Algoritmo: Leitner.

Caixas com intervalo dobrando: 1, 2, 4, 8, 16, 32 dias.

Cartão novo passa por uma fase de aprendizado: precisa ser acertado em três
dias seguidos. Errar durante o aprendizado reinicia a contagem.

Ao concluir o aprendizado, o cartão entra na caixa de 2 dias.

Acertar sobe uma caixa. Errar manda o cartão para a caixa de 1 dia, e não de
volta para o aprendizado.

O mecanismo de revisão é modular: trocar o algoritmo de agendamento não deve
exigir mexer no resto.

### Progresso

Guarda, por cartão, apenas onde ele está: em aprendizado com a contagem de
dias seguidos acertando, ou em revisão com o número da caixa. Mais a data da
última revisão.

Não há registro de cada revisão individual. O painel planejado sai do estado
atual e não precisa de histórico.

O streak é a exceção e guarda dois valores próprios: o último dia estudado e a
contagem de dias seguidos. Independe do estado dos cartões.

Onde o progresso é armazenado ainda não foi decidido.

### Painel

É a porta de entrada do app. Mostra o estado atual, não uma linha do tempo.

Contém: entrada para a sessão de revisão, as caixas do Leitner, streak, e a
porcentagem do HSK coberto.

Em aberto: se as caixas mostram as palavras em si ou só a contagem de cada uma,
e o que conta como "coberto".

### Ordem de construção

1. Catálogo de palavras
2. Mecanismo de revisão
3. Painel
4. Frases de exemplo

A regra que define essa ordem: primeiro o que produz dado, depois o que exibe
dado. O painel mostra estatística sobre histórico de revisões, então não há
como validá-lo antes de o histórico existir.

## Em aberto

Nada abaixo foi decidido. Não assuma resposta para nenhum destes pontos.

**Mecanismo de revisão**

- Como a fila do dia é montada
- Cota de cartões novos por dia
- Algoritmo de agendamento. SM-2 foi citado mas não escolhido, e a avaliação
  em dois botões exigiria adaptá-lo
- O que acontece ao fim da sessão

**Progresso**

- Onde é armazenado e em que formato
- O que o histórico guarda

**Painel**

- O que mostra

**Catálogo de frases**

- Formato de armazenamento
- Quantas frases por palavra e como são escolhidas

**Conteúdo**

- Quanto da definição do CC-CEDICT entra no cartão, para a palavra e para os
  componentes. Decidir com registros reais na tela, não no abstrato
- Qual repositório específico do HSK 3.0 usar

**Entrega**

- Como o app é aberto e usado no dia a dia
- Tecnologia do frontend
