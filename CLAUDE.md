# CLAUDE.md

## Acesso à infraestrutura e regras de operação

Conectores ativos: Vercel (time Olie Hub), Supabase (organizações Olie Hub, Escalla, Casa Verde e A3), Cloudflare (DNS de todos os domínios), GitHub (conta rivodigital) e Railway. Use-os diretamente sempre que precisar, sem pedir ao Junior para fazer nada manualmente: rodar SQL e migrações, deploy e redeploy, variáveis de ambiente, domínios, DNS, commits e PRs.

Regras:
- Faça sozinho tudo que for reversível. Antes de mudar algo, anote o valor anterior para dar para reverter.
- Pergunte antes de qualquer coisa destrutiva: apagar tabela, dados, projeto, domínio, registro DNS ou variável, ou trocar chaves de produção.
- No fim, diga em português o que foi feito e o que ficou pendente.
