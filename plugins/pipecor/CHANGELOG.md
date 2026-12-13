# Changelog

## 0.2.0 — Em preparação

- Mesmo catálogo explícito e mesmos procedimentos dos plugins PipeCor para Claude e ChatGPT. Requer nova autorização.
- Prévia e confirmação do follow-up de WhatsApp pelo card.
- A operação genérica do dono permanece disponível na conexão MCP personalizada.


## 0.1.5 — 2026-12-11

- README e manifesto descrevem em palavras simples o que as ferramentas do
  conector podem fazer: enviar mensagens, excluir e cancelar, registrar
  pagamentos (sem movimentar dinheiro) e mudar acesso. Pedido da política do
  diretório da Anthropic.

## 0.1.4 — 2026-12-11

- Texto do plugin dentro da política do diretório da Anthropic: o README do
  plugin deixa de trazer comandos de instalação, nomes de arquivos de
  configuração e endereços; a skill de conciliação troca nomes de campo com
  ponto (que pareciam endereços) por "campo X do bloco Y"; o comando
  `/conciliar` deixa de usar variável no texto.
- README diz que o plugin é feito e mantido pelo próprio PipeCor.

## 0.1.3 — 2026-10-07

- Nome de exibição "PipeCor" e links de documentação, suporte e termos de
  serviço na listagem do diretório.

## 0.1.2 — 2026-10-07

- Ícone da listagem e política de privacidade no manifesto, para o diretório
  da Anthropic.

## 0.1.1 — 2026-10-07

- Licença MIT e README com o que o plugin acessa, para o diretório da
  Anthropic.
- Conciliação: saldo diário pela consulta só leitura
  `pipecor_run_read_operation`.

## 0.1.0 — 2026-10-07

- Conector MCP do PipeCor (`https://mcp.pipecor.com/mcp`).
- Skill `conciliacao-bancaria` e comando `/conciliar`. Base: conciliação de
  18 meses de histórico de uma corretora — créditos parciais, lotes, imposto
  retido, valor acima do previsto, chave de idempotência, bonificações e
  limites atuais.
