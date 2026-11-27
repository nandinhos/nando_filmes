# AGENTS.md — Regras de Operação do Estúdio `nando_filmes`

Este workspace é um estúdio autônomo de criação e produção de filmes curtos e contínuos integrados ao **Google Flow** via `flow-mcp`.

## 1. Carregamento Obrigatório de Contexto

Ao iniciar qualquer sessão para criar, revisar ou continuar um filme:
1. Leia [config/master-prompt.md](config/master-prompt.md) — define o fluxo estrito em 3 etapas (`Ideia -> História -> Produção`) e as Regras de Continuidade.
2. Leia [config/defaults.json](config/defaults.json) — define o modelo de vídeo padrão (`Omni 1.2 Flash`), resolução (`720p` / draft `360p`), teto de créditos e idiomas.
3. Leia [config/production-guide.md](config/production-guide.md) — contém regras empíricas do `flow-mcp` (Character Lock, anti-padrões, prompts em inglês, montagem e áudio).
4. Use [templates/HISTORIA.template.md](templates/HISTORIA.template.md) como molde obrigatório para todo novo filme.

## 2. Organização por Filme (Público vs. Privado)

- `filmes/<slug-curto>/`: Filmes modelo/inspiração públicos para a comunidade dev (versionados sem arquivos de mídia pesada).
- `meus-filmes/<slug-curto>/`: Projetos pessoais/privados do usuário (**totalmente ignorados no `.gitignore`**; só sobem para o Git se o usuário mover ou autorizar explicitamente).

Todo filme segue a mesma estrutura interna:
- `HISTORIA.md`: fonte única da verdade (roteiro, personagem fixa, prompts em inglês, estado de cada plano e registro de continuidade).
- `assets/`: imagens de referência (`assets/referencias/`), retrato do personagem, frame inicial e últimos frames extraídos.
- `clips/`: clipes individuais gerados (`plano-01.mp4`, `plano-02.mp4`, etc.).
- `audio/`: narrações gravadas e trilha sonora opcional (`musica.mp3` / `trilha.wav`).
- `output/`: filme montado final (`<slug>-final.mp4`).

## 3. Protocolo de Execução & Segurança

- **Git**: Trabalhe no Modo Clássico (`dev -> main`), com commits sempre na branch `dev` em Português do Brasil (sem emojis ou rodapés de co-autoria).
- **Créditos**: Nunca execute `flow_generate` sem antes validar `flow_status` e confirmar que o saldo cobre o lote solicitado.
- **Prompts**: Conversa e narração sempre em `pt-BR`; prompts enviados ao Flow sempre em `en` com a cláusula de continuidade e bloqueio de legendas.
- **Estado**: Após cada plano concluído ou refeito, atualize imediatamente a tabela de planos e a seção `Registro de Continuidade` em `filmes/<slug>/HISTORIA.md` para permitir retomada em outro dia.
