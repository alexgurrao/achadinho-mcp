# Achadinho MCP
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-alexgurrao-achadinho-mcp-8448b46f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-alexgurrao-achadinho-mcp-8448b46f)


Servidor MCP remoto e gratuito do [Achadinho](https://ofertasachadinhos.com.br/) para buscar e comparar produtos reais à venda no Brasil, com preço conferido e datado, loja e link de compra na loja oficial. Somente leitura, sem login e sem chave de API.

- **Endpoint:** `https://ofertasachadinhos.com.br/mcp` (Streamable HTTP)
- **Registro oficial MCP:** `br.com.ofertasachadinhos/achadinho`
- **Como conectar:** https://ofertasachadinhos.com.br/conectar/

```json
{
  "mcpServers": {
    "achadinho": { "type": "streamable-http", "url": "https://ofertasachadinhos.com.br/mcp" }
  }
}
```

Claude Code: `claude mcp add --transport http achadinho https://ofertasachadinhos.com.br/mcp`

Ferramentas incluem busca de produtos por termo e orçamento, recomendação a partir de uma necessidade, comparação entre lojas, ofertas do dia, cupons verificados e guias de compra (11 ferramentas).

Transparência: links de compra são de afiliado e podem gerar comissão para o Achadinho, sem custo extra para você. A compra acontece sempre na loja oficial; preços mudam, confira antes de comprar.

Licença MIT para os arquivos deste repositório.
