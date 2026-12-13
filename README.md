# fuxi

Ferramenta pessoal de estudo de vocabulário chinês com repetição espaçada
(Leitner), seguindo o HSK 3.0. Uso local, backend em TypeScript sobre Node.

## Requisitos

- Node 24+ (o projeto roda `.ts` direto, sem passo de build)

## Como usar

Instalar dependências:

    npm install

Rodar um arquivo:

    node src/main.ts

## Scripts

- `npm run typecheck` — confere os tipos (tsc, não gera arquivos)
- `npm test` — roda os testes (runner nativo do Node)
- `npm run lint` — lint e formatação (Biome)

## Fontes de dados e licenças

Dados importados de arquivos estáticos de terceiros:

- Lista HSK 3.0 — palavras, pinyin, significado, nível
- CC-CEDICT — significado e pinyin dos caracteres · CC BY-SA 4.0
- Make Me a Hanzi — ordem de traços · dados derivados de fontes Arphic,
  Arphic Public License
- Tatoeba — frases de exemplo · CC BY 2.0 FR
