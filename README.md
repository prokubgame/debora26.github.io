# Painel de Inscrições · Débora Influem 2026

Painel web estático (HTML/CSS/JS puro, sem back-end) que lê os dados de
inscrição direto da sua planilha e mostra KPIs, gráficos e uma área de
pesquisa das inscritas. Feito para ser hospedado no **GitHub Pages**.

## Arquivos

```
index.html          -> a página inteira (layout, estilos e lógica)
dados/inscricoes.xlsx -> exemplo de planilha (dados atuais exportados por você)
```

## Como publicar no GitHub Pages

1. Crie um repositório novo (ou use um existente) e suba estes dois itens
   mantendo a mesma estrutura de pastas: `index.html` na raiz e o arquivo
   da planilha dentro de `dados/`.
2. No GitHub, vá em **Settings > Pages** e ative o Pages apontando para a
   branch `main` (pasta raiz `/`).
3. Pronto — o link do GitHub Pages (algo como
   `https://seuusuario.github.io/seurepositorio/`) já vai mostrar o painel
   carregando os dados de `dados/inscricoes.xlsx`.

## Onde apontar a sua planilha

Abra `index.html`, procure pelo bloco `CONFIG` perto do início da tag
`<script>` (comentário **CONFIGURAÇÃO DA FONTE DE DADOS**):

```js
const CONFIG = {
  DATA_URL: "dados/inscricoes.xlsx",
  SHEET_NAME: "debora-influem-2026 - inscricoe",
};
```

- **DATA_URL**: caminho (ou link) da planilha.
  - Se o arquivo estiver dentro do repositório, use o caminho relativo,
    por exemplo `"dados/inscricoes.xlsx"`.
  - Se preferir manter a planilha no Google Sheets, publique-a como CSV
    (**Arquivo > Compartilhar > Publicar na Web > formato CSV**) e cole
    aqui o link gerado.
- **SHEET_NAME**: nome exato da aba que contém a lista de inscritas
  (só é considerado quando `DATA_URL` aponta para um `.xlsx`/`.xls`; para
  CSV essa opção é ignorada). Atualize esse valor sempre que renomear a
  aba na sua planilha.

Sempre que você atualizar o arquivo `dados/inscricoes.xlsx` no repositório
(ou a planilha publicada, se usar a opção do Google Sheets), o painel
publicado reflete os novos dados automaticamente — não é preciso mexer no
código de novo.

## Por que a pré-visualização aqui no chat mostra "dados de exemplo"

Dentro do chat, a prévia do `index.html` roda isolada, sem um servidor de
verdade por trás — então a busca por `dados/inscricoes.xlsx` falha e a
página automaticamente usa uma cópia dos dados atuais que ficou **guardada
dentro do próprio arquivo** (bloco `EMBEDDED_SAMPLE_ROWS`, logo abaixo do
`CONFIG`), só para a demonstração não ficar vazia. Isso é esperado e não
precisa de nenhuma correção.

Depois de publicar no GitHub Pages com `dados/inscricoes.xlsx` no lugar
certo, a página passa a buscar o arquivo de verdade primeiro — os dados de
exemplo só voltam a aparecer se, por algum motivo, o arquivo real não for
encontrado (e nesse caso um aviso amarelo aparece no topo avisando disso).

## Atualizar os dados sem editar código

No topo da página existe o botão **"Carregar planilha manualmente"**, que
permite testar qualquer arquivo `.xlsx`/`.xls`/`.csv` do seu computador
sem precisar publicar nada — útil para conferir como ficam os KPIs antes
de subir uma nova versão da planilha para o repositório.

## O que o painel mostra

- **KPIs**: inscritas confirmadas, receita confirmada (+ ticket médio),
  NPS do evento (com base na pergunta de recomendação de 0 a 10) e
  percentual de quem já esteve no Dorcas 2025.
- **Gráficos**: inscrições acumuladas ao longo do tempo, estado civil,
  cidades de origem e campus/igreja informados.
- **Resumo operacional**: distribuição por status (confirmada, pendente,
  cancelada) e por forma de pagamento.
- **Pesquisar inscritas**: busca por nome + filtros por cidade, campus e
  status, com tabela paginada.

## Observação sobre o formato do arquivo original

O arquivo `.xlsx` que você enviou estava salvo no formato **"OOXML
estrito"** (um modo do Excel que algumas ferramentas, incluindo a
biblioteca usada nesta página, não leem bem). O arquivo em
`dados/inscricoes.xlsx` já foi resalvo no formato padrão do Excel e
funciona normalmente. Se no futuro você reexportar a planilha e o painel
mostrar erro ao carregar, abra o arquivo no Excel (ou Google Sheets) e
salve novamente como **"Pasta de Trabalho do Excel (.xlsx)"** padrão
antes de subir ao repositório.
