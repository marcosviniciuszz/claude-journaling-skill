# claude-journaling-skill

🇺🇸 Read in English? [Click here](../README.md).

Um diário compartilhado entre as sessões do Claude Code: cada sessão registra o que fez num único arquivo, e toda sessão nova já começa sabendo o que as outras fizeram.

- Uma entrada curta por coisa relevante (PR, deploy, troca de env, diagnóstico, decisão), sem segredos.
- Duas semanas "quentes" (a passada e a atual) carregadas em toda sessão.
- Semanas mais antigas arquivadas em `diario/`, lidas só com sua aprovação para não sobrecarregar o contexto.

Sem comandos para decorar: é só instalar e o Claude passa a ter uma memória rápida do que já foi feito, para nunca refazer nem passar por cima do trabalho de outra sessão.

## Como usar

Não precisa instalar nem configurar nada: é só copiar o [PROMPT.md](PROMPT.md) e colar numa sessão do Claude Code. Se o Claude precisar de algo (como a pasta a usar), ele pergunta.

## Como funciona

<p align="center"><img src="../assets/how-it-works.pt-BR.svg" alt="Como funciona" width="900"></p>

1. Quando uma sessão termina algo relevante, ela acrescenta uma linha no `DIARIO.md`.
2. Toda sessão nova aberta na pasta (ou numa worktree dentro dela) carrega o `DIARIO.md` sozinha.
3. Todo domingo, as semanas mais antigas que a passada vão para `diario/<domingo>.md`, um arquivo por semana, nunca sobrescrito.
4. As semanas arquivadas ficam fora do contexto. O Claude só lê alguma depois de te perguntar.
