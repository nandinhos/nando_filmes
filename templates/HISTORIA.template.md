# História & Produção: <Título do Filme>

> - **Slug**: `<slug-do-filme>`
> - **Estilo Visual**: `<ex: Stop-Motion / Cartoon 3D / Neo-Noir Fotorealista>`
> - **Modelo & Resolução**: `<ex: Omni 1.2 Flash / 720p>`
> - **Proporção (`aspect_ratio`)**: `<16:9 ou 9:16>`
> - **Duração Alvo**: `<ex: 30 s (3 planos)>`
> - **Projeto no Google Flow**: `<nome ou UUID do projeto>`

---

## 1. Personagem Principal (Trava Canônica)

- **Nome**: `<Nome>`
- **Asset ID no Flow**: `<asset:nome>` *(preencher após criação via `flow_character`)*
- **Descrição Fixa (pt-BR)**:
  > `<Descrição completa de rosto, idade, cabelo, olhos, roupas, cores e estilo visual>`
- **Prompt Lock (EN — copiar literalmente em todos os planos)**:
  > `<Exact English visual description of age, face, eyes, hair, outfit, colours and rendering style>`

---

## 2. Sequências & Cenários

- **Sequência 1 — `<Nome da Sequência>`**:
  - **Local**: `<Descrição fixa do espaço>`
  - **Iluminação**: `<Direção de luz, paleta de cores e clima constantes>`
  - **Plano de Passagem para a próxima sequência**: `<ex: sai pela porta à direita / câmera recua para o corredor>`

---

## 3. Lista de Planos (10 segundos por plano)

| # | Sequência | Ação Única (10s) | Câmera | Narração (pt-BR, ≤ 20 palavras) | Arquivo | Estado |
|---|---|---|---|---|---|---|
| 01 | Seq 1 | `<Ação simples e fechada>` | `<ex: Plano médio, câmera fixa>` | `"<Frase curta para este plano>"` | `clips/plano-01.mp4` | `por fazer` |
| 02 | Seq 1 | `<Continuação exata do frame final do 01>` | `<ex: Slow push-in>` | `"<Frase curta para este plano>"` | `clips/plano-02.mp4` | `por fazer` |
| 03 | Seq 1 | `<Fechamento ou gancho>` | `<ex: Plano aberto estático>` | `"<Frase curta para este plano>"` | `clips/plano-03.mp4` | `por fazer` |

---

## 4. Prompts Técnicos por Plano (EN)

### Plano 01
- **Frame Inicial (Nano Banana)**:
  > `<Prompt em inglês para gerar a imagem inicial em assets/frame-inicial.png (0 créditos)>`
- **Prompt de Vídeo**:
  > `<Subject + single closed action + camera + location + visual style + lighting>. single continuous shot, no cuts, no jump cuts, nothing appears out of nowhere, character stays visible, exact same visual style and exact same face from the first frame, NO SUBTITLES, NO CAPTIONS, NO TEXT OF ANY KIND ON SCREEN.`

### Plano 02
- **Origem**: Último frame do Plano 01 (`assets/last-frame-01.png` ou `chain_previous`)
- **Prompt de Vídeo**:
  > `<Subject + single closed action continuing seamlessly from previous frame + camera + location + visual style + lighting>. single continuous shot, no cuts, no jump cuts, nothing appears out of nowhere, character stays visible, exact same visual style and exact same face from the first frame, NO SUBTITLES, NO CAPTIONS, NO TEXT OF ANY KIND ON SCREEN.`

### Plano 03
- **Origem**: Último frame do Plano 02 (`assets/last-frame-02.png` ou `chain_previous`)
- **Prompt de Vídeo**:
  > `<Subject + single closed action continuing seamlessly from previous frame + camera + location + visual style + lighting>. single continuous shot, no cuts, no jump cuts, nothing appears out of nowhere, character stays visible, exact same visual style and exact same face from the first frame, NO SUBTITLES, NO CAPTIONS, NO TEXT OF ANY KIND ON SCREEN.`

---

## 5. Registro de Continuidade (Para Retomada em Outro Dia)

- **Último Plano Concluído**: `Nenhum (0/3)`
- **Caminho do Último Frame Salvo**: `N/A`
- **Áudio de Narração Gerado**: `Não`
- **Vídeo Final Montado**: `N/A`
- **Histórico de Sessões**:
  - `YYYY-MM-DD`: Roteiro estruturado (`por fazer`).
