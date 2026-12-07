Quero instalar um diário compartilhado entre as sessões do Claude Code. Todas as sessões abertas numa pasta registram o que fizeram num único arquivo, carregado automaticamente em toda sessão nova, para uma saber o que as outras já fizeram.

## Antes de criar qualquer coisa, me pergunte (tudo de uma vez)

1. **Pasta:** qual pasta vai ter o diário? Normalmente a pasta-mãe dos repositórios (ex.: `~/projetos`). Sessões abertas nela ou em qualquer subpasta/worktree dentro dela vão usar o diário.
2. **Idioma** das entradas (padrão: o idioma desta conversa).
3. **Semanas quentes:** quantas semanas ficam no diário carregado em toda sessão (padrão: 2, a passada e a atual).
4. **O que registrar:** sugira o padrão abaixo e pergunte se quero mudar algo.

Se a pasta já tiver um `CLAUDE.md`, não sobrescreva: acrescente a seção do diário no fim. Se já existir `DIARIO.md` ou `diario/`, me avise antes de mexer.

## O que criar

Troque `<PASTA>` pelo caminho absoluto, `<DOMINGO>` pelo domingo em que começa a semana mais antiga das semanas quentes (com 2 semanas: o domingo mais recente, ou hoje se for domingo, menos 7 dias) e ajuste os textos ao idioma e ao número de semanas escolhidos.

### `<PASTA>/DIARIO.md`

```markdown
# Diário das sessões

Semana desde: <DOMINGO>

```

### `<PASTA>/diario/`

Pasta vazia, para as semanas arquivadas.

### `<PASTA>/CLAUDE.md` (seção do diário)

```markdown
## Diário compartilhado entre sessões
O arquivo `DIARIO.md` (nesta pasta) é o diário das sessões do Claude. Ele é carregado abaixo em toda sessão — use para saber o que outras sessões já fizeram.

Regras:
- Ao terminar algo relevante (PR aberto, deploy, troca de env/secret, diagnóstico concluído, decisão tomada), acrescente **uma entrada curta** no fim do `DIARIO.md` em `<PASTA>/DIARIO.md` (caminho absoluto, mesmo estando numa worktree).
- Formato: `- **AAAA-MM-DD HH:MM** · <repo/área> · <o que foi feito, 1–2 linhas> · <link do PR/ticket se houver>`
- Nada de segredos, tokens ou valores de env no diário. Sem textos longos.
- Não apague entradas de outras sessões.

Arquivo semanal (todo domingo):
- O `DIARIO.md` guarda duas semanas "quentes": a passada e a atual. O cabeçalho tem `Semana desde: AAAA-MM-DD`, o domingo em que começa a semana passada.
- Antes de escrever, calcule o domingo de início da semana passada (domingo mais recente, ou hoje se for domingo, menos 7 dias). Se o cabeçalho for anterior a ele, mova as entradas anteriores a essa data para `<PASTA>/diario/<domingo da semana da entrada>.md` (um arquivo por semana, com cabeçalho `Semana desde: <esse domingo>`; se já existir, acrescente no fim) e atualize o cabeçalho do `DIARIO.md` para a nova data. Nunca sobrescreva nem apague um arquivo de `diario/`.

Semanas antigas (`diario/`):
- Não são carregadas nas sessões, para não ocupar contexto. Não leia nem pesquise nada em `diario/` por conta própria.
- Se o diário da semana não bastar e uma semana antiga puder ajudar, pergunte antes ("posso olhar o diário da semana de 23/11?") e só leia com o "sim" do usuário, apenas a(s) semana(s) aprovada(s).
- Se o usuário pedir explicitamente para olhar o histórico, pode ler direto.

@DIARIO.md
```

O `@DIARIO.md` precisa ficar no fim do `CLAUDE.md`: é ele que faz o Claude Code carregar o diário em toda sessão.

## No fim

Me mostre o que foi criado e lembre que a regra vale a partir da próxima sessão aberta na pasta.
