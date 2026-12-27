# Claude MCP: Google Contatos

O Claude MCP liga o assistente Claude (Anthropic) à agenda do Google Contatos de quem opera
esta instância, por meio do conector de código aberto
[mcp-google-contatos](https://github.com/danielsdian/mcp-google-contatos).
É um app de uso próprio: não é oferecido ao público e não aceita cadastro.

## O que o app faz

- Busca, lista e mostra contatos.
- Compara a agenda com o cadastro de um sistema de gestão imobiliária (ERP) e aponta diferenças.
- Cria e atualiza contatos, sempre com prévia e confirmação. Não exclui contatos.

## Por que ele pede acesso aos contatos

O escopo `https://www.googleapis.com/auth/contacts` é usado somente para as funções acima, a
pedido de quem opera o app.

## Privacidade

Leia a [Política de Privacidade](privacidade.md).
