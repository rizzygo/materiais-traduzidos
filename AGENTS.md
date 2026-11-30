# AGENTS.md: instruções para agentes de IA

Vale para qualquer agente (Claude Code, Codex, Gemini CLI, Copilot, Cursor). O `CLAUDE.md` só aponta para cá.

## O que é

Traduções para o português do Brasil de materiais abertos de tecnologia. Uma pasta por projeto traduzido.

## Regras

- **Licença primeiro.** Só traduza material cuja licença permite adaptar e publicar. Copie o arquivo de licença do original para a pasta e mantenha a mesma licença na tradução. Sem licença ou com todos os direitos reservados, não entra.
- **A MIT da raiz não vale para as traduções.** Ela cobre só os arquivos do próprio repositório. Cada pasta de tradução fica com a licença do original.
- **Crédito e versão.** O README de cada pasta diz o autor, o link e o commit do original usado na tradução. Atualize a tabela do README da raiz.
- **Só o texto.** Comandos, saídas, código, arquivos de configuração e links ficam iguais ao original.
- **Fiel ao original.** Não acrescente nem tire conteúdo. Nota da tradução vai no README da pasta, nunca no meio do texto traduzido.
- **Português do Brasil**, voz ativa, frases curtas. Termos técnicos consolidados ficam em inglês (deploy, pod, cluster, commit, pull request).
- **Git:** branch e pull request para a `main`. Nada de `git push --force`.

## Commits

Conventional Commits em português, com a pasta no escopo: `feat(kubernetes-the-hard-way): ...`.
