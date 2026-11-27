# nando_filmes — Estúdio de Cinema Autônomo (Antigravity + Google Flow)

Projeto estruturado para criação, direção, narração e montagem automática de filmes curtos com consistência visual de personagem e planos contínuos via **Google Flow MCP** (`flow-mcp`).

## Estrutura do Projeto

```text
nando_filmes/
├── .gitignore                   # Ignora mídias pesadas geradas localmente (.mp4, .png, .wav)
├── .mcp.json                    # Conexão local com o servidor flow-mcp
├── AGENTS.md                    # Diretrizes de operação do agente neste estúdio
├── README.md                    # Esta documentação
├── config/
│   ├── master-prompt.md         # Protocolo diretor (Ideia -> História -> Produção -> Continuação)
│   ├── production-guide.md      # Guia técnico de modelos, custos, Character Lock e anti-padrões
│   └── defaults.json            # Parâmetros operacionais padrão (Omni 1.2 Flash, 720p, 10s, pt-BR)
├── templates/
│   └── HISTORIA.template.md     # Template padrão de roteiro e estado de continuidade
├── docs/
│   └── referencias/             # Análises e referências externas
├── filmes/                      # Filmes modelo / vitrine pública para a comunidade dev
│   └── <slug-do-filme>/
│       ├── HISTORIA.md          # Roteiro, trava de personagem, prompts e status de cada plano
│       ├── assets/              # Imagens iniciais, frames de continuidade e trilha opcional
│       ├── clips/               # Clipes de 10s gerados por plano
│       ├── audio/               # Faixas de narração
│       └── output/              # Vídeo final montado (.mp4)
└── meus-filmes/                 # Projetos pessoais/privados (ignorado no .gitignore)
```

## Como Usar

### 1. Iniciar um Novo Filme
Peça ao Antigravity: *"Vamos criar um novo filme seguindo o master prompt"* (ou *"Mostre as ideias da Etapa 1"*).
1. **Etapa 1 (A Ideia)**: Escolha uma das 5 opções sugeridas ou digite a opção 6 com a sua ideia + duração (`30 s`, `1 min`, `3 min` ou `5 min`).
2. **Etapa 2 (A História)**: O agente cria `filmes/<slug>/HISTORIA.md`, mostra o resumo e a estimativa de créditos. Responda **`avança`** para aprovar.
3. **Etapa 3 (Produção)**: O agente cria a personagem, gera o frame inicial gratuito, produz cada plano encadeado pelo último frame, grava a narração e monta o `.mp4` final.

### 2. Continuar um Filme Outro Dia
Se os créditos acabarem no meio de um filme longo, basta dizer em uma nova sessão:
> *"Continua o filme `<slug>`"* (ou *"Continua o filme"*).

O agente lerá o arquivo `HISTORIA.md`, pegará o último frame do último plano `feito` e retomará a produção do ponto exato onde parou.

### 3. Comandos Úteis do `flow-mcp`

- **Autenticar ou abrir o navegador do Flow**:
  ```bash
  cd /home/nandodev/flow-mcp && npm run login
  ```
- **Abrir o painel visual local (Flow Studio)**:
  ```bash
  cd /home/nandodev/flow-mcp && npm run studio
  ```
  Acesse em seguida `http://127.0.0.1:8787`.
