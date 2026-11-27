# Guia Técnico de Produção & Fidelidade — Google Flow (`flow-mcp`)

Este documento consolida as boas práticas empíricas e limitações técnicas extraídas do driver oficial `flow-mcp` (`src/playbook.ts`) para garantir vídeos contínuos, personagens consistentes e uso eficiente de créditos.

---

## 1. Tabela de Modelos e Custos Reais

Os valores abaixo refletem a tabela atual do Google Flow operada via `flow-mcp`:

| Modelo | Tipo | Duração | Custo (720p) | Custo (360p) | Indicação de Uso |
|---|---|---|---|---|---|
| **Nano Banana 2.1** | Imagem | — | **0 créditos** | **0 créditos** | Criação de keyframes, retratos e referências antes de gastar com vídeo. |
| **Omni 1.2 Flash** | Vídeo (Padrão) | 3s a 15s | **3 cr/s** até 10s (10s = **30 cr**)<br>**6 cr/s** após 10s (15s = **60 cr**) | **1 cr/s** (10s = **10 cr**, 15s = **20 cr**) | Modelo principal. Melhor consistência facial e menor taxa de saltos. |
| **Omni 1.1 Flash** | Vídeo (Legado) | 4/6/8/10s | 7 / 10 / 12 / **15 cr** | 4 / 5 / 6 / **7 cr** | *Descontinuado em 5 de Dezembro.* |
| **Veo 3.1 - Lite** | Vídeo | Fixo 8s | **10 créditos** | — | Alternativa econômica para planos curtos de 8s. |
| **Veo 3.1 - Fast / Quality** | Vídeo (Legado) | Fixo 8s | 20 / 100 cr | — | *Descontinuados em 5 de Dezembro.* |

### Estratégia Rascunho vs. Produção
- **Teste de enquadramento e movimento (Draft)**: Use `360p` no Omni 1.2 Flash (**10 créditos** para 10s). Permite validar movimento e continuidade gastando 1/3 dos créditos.
- **Render Final**: Use `720p` no Omni 1.2 Flash (**30 créditos** para 10s — exige `max_credits: 30` na chamada, pois o default do MCP é 25).
- **Regra dos 10 segundos**: Nunca peça clipes de 11s a 15s sem real necessidade, pois cada segundo acima de 10s custa o dobro (6 créditos/s em 720p).

---

## 2. Anatomia do Prompt Perfeito (Prompts em Inglês)

Todos os prompts enviados ao Google Flow devem ser redigidos em **Inglês**, seguindo rigorosamente esta ordem de 6 camadas:

```
1. Sujeito e Ação (o que acontece segundo a segundo)
2. Enquadramento e Movimento de Câmera (explícito)
3. Cenário e Localização
4. Estilo Visual e Textura
5. Iluminação e Atmosfera
6. Som/Cláusula de Controle e Bloqueio de Legendas
```

### Exemplo Bom vs. Ruim

- **Ruim**: *"Maya entra no beco, vê um holograma, pega o celular e corre para as escadas enquanto chove e saem faíscas."*
  *(Muitas ações em 10s, objeto difícil, mudança de local e falta de câmera definida).*
- **Bom**: *"Maya Cruz (28-year-old Afro-Brazilian woman, short copper-tipped dreadlocks, matte black bomber jacket with subtle glowing cyan collar, brown eyes) walks forward five steady steps out of a narrow alley onto the wet sidewalk edge and stops looking ahead. Medium shot, slow steady forward tracking camera at eye level. Rainy cyberpunk alleyway at night with neon reflections on wet asphalt. Photorealistic 3D animation style, moody chiaroscuro lighting with cyan and amber glow. single continuous shot, no cuts, no jump cuts, nothing appears out of nowhere, character stays visible, exact same visual style and exact same face from the first frame, NO SUBTITLES, NO CAPTIONS, NO TEXT OF ANY KIND ON SCREEN."*

---

## 3. Protocolo de Fidelidade de Personagem (Character Lock)

1. **Criação por Descrição (`flow_character`)**:
   - Crie a personagem com descrição detalhada (`describe`).
   - **Nunca faça upload de foto realista humana para gerar vídeos**: o Flow frequentemente bloqueia a geração de vídeo alegando possível semelhança com figura pública real.
2. **Injeção Repetitiva**:
   - O Flow não possui memória implícita entre cenas. Repita a ficha visual completa (idade, etnia, cabelo, olhos, roupas e cores) em **100% dos prompts**.
3. **Encadeamento vs. Referência de Personagem (`flow_continue` vs `chain_previous`)**:
   - O compositor padrão do Flow aceita **ou** frame inicial **ou** imagens de referência, nunca os dois juntos.
   - Use `chain_previous: true` dentro de um mesmo lote `flow_generate` para manter continuidade visual pura do último frame.
   - Quando for necessário iniciar exatamente do último frame de um vídeo já salvo **e** manter o asset da personagem anexado ao mesmo tempo, utilize a ferramenta **`flow_continue`** (que aciona o Agent Mode do Flow para combinar os dois).

---

## 4. Catálogo de Anti-Padrões (O que Evitar)

Com base nos testes registrados no `flow-mcp`:

1. **Proibição de Negativos**: Nunca escreva o que você *não* quer ver (ex: *"she is not holding a phone"*). Modelos de difusão interpretam a palavra *"phone"* e adicionam o objeto na cena. Descreva o que as mãos *estão* fazendo (*"both hands resting calmly at her sides"*).
2. **Mudança de Cenário com Timestamp**: Nunca escreva *"at 6 seconds the alley opens onto a square"*. O modelo gera um *jump cut* seco no segundo 6. Se o ambiente precisa mudar, descreva o novo espaço desde o início do prompt sem marcador de tempo, ou faça a transição entre sequências com um plano de passagem.
3. **Curvas de Veículos ou Câmera Lateral**: Nunca peça para um sujeito ou veículo "virar à esquerda/direita" enquanto a câmera acompanha à frente ou ao lado; o modelo faz o objeto deslizar de lado de forma artificial. Mantenha o deslocamento reto.
4. **Canudos Transparentes e Líquidos**: Modelos de vídeo não simulam líquido subindo em canudo transparente. Use canudo opaco ou faça a personagem beber direto da borda do copo.
5. **Giro de Produtos/Objetos 180°**: Nunca gire uma garrafa, celular ou objeto de ponta-cabeça e de volta; a tampa ou tela troca de lado no meio do giro.
6. **Elementos de Micro-Física**: Evite pedir confetes, multidões complexas, vidros quebrando, objetos arremessados ou passados de uma mão para outra.
7. **Legendas Fantasmas**: O Omni às vezes queima texto distorcido na tela quando há falas implícitas. Sempre abra ou feche prompts de vídeo com `NO SUBTITLES, NO CAPTIONS, NO TEXT OF ANY KIND ON SCREEN`.

---

## 5. Pipeline de Áudio, Narração e Montagem

1. **Narração (`flow_narrate`)**:
   - **Gemini TTS**: Usa as vozes oficiais do Google (exige chave gratuita do Google AI Studio configurada no Flow Studio ou `GEMINI_API_KEY`). Possui limite diário (~10 requisições), portanto gere múltiplas falas num lote separado por pausas longas ou utilize `voice_lines` no `flow_assemble`.
   - **Kokoro (Fallback Local)**: 28 vozes em inglês rodando 100% localmente sem limite de uso ou chave.
   - **Limite de Texto por Plano**: Máximo de **20 palavras** por plano de 10 segundos para não atropelar o ritmo visual.
2. **Montagem (`flow_assemble`)**:
   - Une os clipes `plano-01.mp4`, `plano-02.mp4`... na ordem exata, aplica a narração sincronizada e adiciona trilha sonora de fundo com redução de volume (*ducking*).
3. **Legendas Opcionais (`flow_transcribe` -> `flow_captions`)**:
   - Caso queira adicionar legendas posteriormente, rode primeiro `flow_transcribe` para revisar e corrigir nomes próprios antes de gravar permanentemente com `flow_captions`.
