# Página Pix (tag NFC)

Página estática que mostra a chave Pix, um botão de copiar e um QR code gerado no próprio navegador.
O QR segue o padrão Pix (BR Code), então o app do banco consegue ler e pagar.

## Como trocar a chave

1. Abra o arquivo `index.html` aqui no GitHub e clique no lápis (Edit).
2. Procure a linha:

   ```js
   const CHAVE_PIX = "COLOQUE-SUA-CHAVE-PIX-AQUI";
   ```

3. Troque só o que está entre as aspas pela chave nova, mantendo as aspas.
4. Clique em **Commit changes**.
5. Em cerca de 1 minuto a página publicada já mostra a chave e o QR novos. O link não muda, então a tag NFC continua funcionando.

## Outros ajustes (opcional)

Logo abaixo da chave:

```js
const NOME   = "Arthur Vieira";
const BANCO  = "";
const CIDADE = "Fortaleza";
```

- `BANCO`: aparece embaixo do nome (ex.: `"Nubank"`). Vazio = só "Pix".
- `NOME` e `CIDADE`: vão dentro do QR code. O padrão Pix exige a cidade do recebedor.

## O que não colocar

Nada de CPF, celular, e-mail ou endereço. A página e o histórico do repositório são públicos.
Para receber, quem paga vê o nome no app do banco antes de confirmar.

## Arquivos

- `index.html` — a página inteira (HTML, CSS e o gerador de QR, sem nenhuma dependência externa).
- `README.md` — este arquivo.
