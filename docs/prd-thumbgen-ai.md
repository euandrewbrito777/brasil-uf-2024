# PRD — ThumbGen AI

## 1. Visão Geral
O **ThumbGen AI** é uma ferramenta de automação de design e marketing para criação de thumbnails de alta performance para YouTube e redes sociais. O diferencial competitivo combina:
- Geração visual automatizada;
- Aplicação de psicologia de cliques por meio de hooks persuasivos;
- Aprendizado de preferências do usuário ao longo do uso.

O objetivo é reduzir drasticamente o tempo de criação manual sem perder consistência visual e potencial de CTR.

## 2. Objetivos de Negócio (SMART)
1. **Redução de tempo**: reduzir o tempo médio de criação de ~30 minutos para **< 1 minuto**.
2. **Performance de cliques**: elevar o CTR médio em **+10%** para conteúdos que usam sugestões de hooks da plataforma.
3. **Conversão de design**: gerar variações prontas em **até 20 segundos** após upload dos ativos.

## 3. Público-Alvo / Personas
### 3.1 YouTubers Solo
- Produzem e publicam conteúdo sem equipe dedicada de design.
- Necessitam velocidade com qualidade visual consistente.

### 3.2 Editores de Vídeo / Social Media
- Precisam produzir múltiplas capas por cliente e canal.
- Precisam adaptar rapidamente para formatos distintos (16:9, 9:16, 1:1).

## 4. User Stories
1. **Como criador**, quero enviar minha foto em PNG e o tema do vídeo para que o sistema sugira textos persuasivos automaticamente.
2. **Como marca**, quero configurar cores e fontes (Brand Kit) para que todas as variações geradas sigam minha identidade visual.
3. **Como usuário multicanal**, quero que uma única criação gere versões para YouTube, Shorts e Instagram automaticamente.

## 5. Requisitos Funcionais
- **RF01 — Upload de ativos**: suporte a PNG com fundo transparente e entrada de texto com tema do vídeo.
- **RF02 — Motor de Hooks**: seleção inteligente de frases de impacto com base em biblioteca de hooks virais.
- **RF03 — Brand Kit**: cadastro de paleta de cores e fontes preferenciais.
- **RF04 — Geração de variações**: criação simultânea de múltiplas opções de layout para escolha do usuário.
- **RF05 — Editor de macros**: ações rápidas com botões de ajuste (ex.: brilho, fonte bold, posição da foto).
- **RF06 — Aspect ratio automático**: adaptação para 16:9, 9:16 e 1:1.
- **RF07 — Aprendizado de preferência**: priorização de hooks e estilos visualmente mais escolhidos em sessões anteriores.

## 6. Requisitos Não Funcionais
- **RNF01 — Tempo de resposta**: processamento de IA e geração de imagem em no máximo **20 segundos**.
- **RNF02 — Efemeridade de dados**: não armazenar imagens finais após encerramento da sessão (download e descarte).
- **RNF03 — Qualidade de saída**: exportação obrigatória em **1280x720 (720p)** para YouTube.
- **RNF04 — Usabilidade**: interface baseada em botões de ação única, evitando complexidade de edição por camadas.

## 7. KPIs de Sucesso
- **CTR Uplift**: variação de cliques antes e depois do uso da ferramenta (meta: +10%).
- **Lead Time de criação**: tempo médio entre upload do PNG e download final.
- **Taxa de retenção de estilo**: frequência de reutilização do Brand Kit sugerido/definido.

## 8. Critérios de Aceite (MVP)
1. Usuário consegue subir PNG + tema e receber sugestões de hooks automaticamente.
2. Usuário consegue salvar e reaplicar Brand Kit em novas gerações.
3. Sistema gera ao menos 3 variações por execução em até 20 segundos.
4. Sistema exporta versões 16:9, 9:16 e 1:1 a partir de uma única criação.
5. Nenhuma imagem final permanece armazenada após finalização da sessão.

## 9. Fora de Escopo (MVP)
- Edição avançada por camadas no estilo Photoshop.
- Biblioteca completa de templates manuais com arrastar e soltar livre.
- Gestão colaborativa multiusuário em tempo real.
