# Plugin PipeCor

O PipeCor é o CRM e financeiro de corretoras de planos de saúde, seguros e
consórcios. Este plugin conecta o Claude à conta PipeCor da corretora e traz
os procedimentos que o conector sozinho não ensina, começando pela
conciliação bancária das comissões recebidas das seguradoras e operadoras.

O plugin é feito e mantido pelo próprio PipeCor.

## O que o plugin acessa

- **Um único servidor:** o conector MCP oficial do PipeCor, autenticado por
  OAuth com o login da própria corretora. As ferramentas respeitam as
  permissões de quem autorizou, e o PipeCor confere a conta e as permissões a
  cada chamada.
- **Nenhum código local:** o plugin não roda scripts nem hooks e não envia
  dados a nenhum outro serviço. Skills e comandos são só instruções em texto.
- **Dados:** ficam no PipeCor. O plugin não guarda nada. A política de
  privacidade e a documentação do conector estão nos links da listagem.

## Primeiro uso

No primeiro uso, o Claude pede para autorizar o PipeCor no navegador. O acesso
segue as permissões da pessoa que autorizou.

## Conteúdo

| Tipo | Nome | Para quê |
| --- | --- | --- |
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
