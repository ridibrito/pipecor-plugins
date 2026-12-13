# Plugin PipeCor

O PipeCor é o CRM e financeiro de corretoras de planos de saúde, seguros e
consórcios. Este plugin conecta o Claude à conta PipeCor da corretora e traz
dois procedimentos para a equipe, o follow-up de WhatsApp pelo card e a
conciliação das comissões recebidas das seguradoras e operadoras.

O plugin é feito e mantido pelo próprio PipeCor.

## O que o plugin acessa

- **Um único servidor:** o conector MCP oficial do PipeCor, autenticado por
  OAuth com o login da própria corretora. As ferramentas respeitam as
  permissões de quem autorizou, e o PipeCor confere a conta e as permissões a
  cada chamada.
- **Nenhum código local:** o plugin não roda scripts nem hooks locais. Skills e comandos são só instruções em texto.
- **Dados:** o Claude recebe os resultados das ferramentas autorizadas. A política de
  privacidade e a documentação do conector estão nos links da listagem.

## O que as ferramentas do conector podem fazer

O conector traz ferramentas de leitura e ferramentas que alteram dados. Cada
uma só aparece se a pessoa marcou a permissão correspondente ao autorizar, e
todas seguem as permissões dela dentro do PipeCor. As que alteram dados vêm
marcadas para o Claude pedir confirmação antes de usar.

- **Enviar:** mandar mensagens aos clientes pelas conversas e canais do
  Atendimento do PipeCor (por exemplo, WhatsApp conectado à corretora).
- **Excluir e cancelar:** excluir contatos, empresas e negócios (a exclusão
  vai para a lixeira do PipeCor), cancelar lotes de repasse e tirar itens de
  um lote.
- **Pagar (só registro):** registrar o recebimento de comissões e o pagamento
  de repasses aos corretores, individualmente ou em lote. O conector **não
  movimenta dinheiro** nem faz transferência bancária: só registra no PipeCor
  um pagamento que já aconteceu fora dele.
- **Responsáveis** — trocar o responsável de um negócio.
- **Criar e alterar:** cadastrar e editar contatos, empresas, negócios,
  tarefas, vendas e processos do ADM, e anexar comprovantes de repasse.

A conexão pode ser revogada a qualquer momento nas configurações de IA e MCP
do PipeCor.

## Primeiro uso

No primeiro uso, o Claude pede para autorizar o PipeCor no navegador. O acesso
segue as permissões da pessoa que autorizou.

## Follow-up pelo card

Peça ao Claude para preparar uma mensagem usando a conversa do negócio.
Escolha o card e o canal se houver mais de uma possibilidade. Confira o
destinatário e o texto e confirme o envio. Enquanto estiver na fila, a
mensagem ainda aguarda envio. No WhatsApp oficial, fora da janela de
24 horas, use um modelo aprovado no Atendimento do PipeCor.

## Conteúdo

| Tipo | Nome | Para quê |
| --- | --- | --- |
| Skill | `follow-up-whatsapp` | Confirmar cliente, canal e texto antes do envio na conversa vinculada ao negócio |
| Skill | `conciliacao-bancaria` | Baixa das comissões a partir do extrato até o saldo bater |
| Comando | `/conciliar` | Atalho para iniciar a conciliação |

## Como adicionar uma skill

1. Crie uma pasta nova em `skills`, com um arquivo `SKILL.md` que tenha o
   frontmatter `name` e `description`. A descrição diz **quando** usar a
   skill; é por ela que o Claude decide carregá-la.
2. Escreva o procedimento como para uma pessoa nova na corretora:
   - passos em ordem;
   - quais ferramentas `pipecor_*` usar e com que campos;
   - o que conferir;
   - quando parar e perguntar.
3. Toda regra deve vir de um caso real. Cite o caso: relatório, cliente,
   período.
4. Regra de negócio (validação, permissão, cálculo) não vai na skill: vai no
   MCP e no banco, para valer com ou sem plugin.
5. Suba a versão no manifesto do plugin (0.x.y → 0.x+1.0 para skill nova,
   0.x.y+1 para ajuste) e registre a mudança no changelog.
6. Valide o plugin e o marketplace antes do PR.
