# AlmaLÍDER® Mentoria — Reconstrução da Landing Page
**Entrega completa · 2026-08-01**

Site: `https://www.almalidermentoria.com.br` · Repositório: `patysn30/almalider-landing` (GitHub Pages) · Arquivo fonte: `index.html`

---

## 1. Auditoria da página anterior

**Tecnologia:** HTML + CSS puro em um único arquivo (`index.html`, ~14KB, zero dependências além do Google Fonts), hospedado via GitHub Pages com domínio próprio (`CNAME`). Sem CMS, sem build step, sem framework. **Veredito: a tecnologia estava certa para o porte do projeto — mantive a mesma stack** (nenhum framework é necessário para uma landing page institucional; JS pesado adicionaria complexidade sem benefício).

**Estrutura existente:** nav → hero → dores (6 itens) → jornada de 4 fases (Sobrevivência/Performance/Influência/Legado) → entregáveis (grid 2 col) → 3 formatos (Individual/Grupo/Empresas) → sobre → FAQ (4 perguntas) → CTA final → footer.

**Pontos fortes preservados:** narrativa progressiva dores→método→prova→ação; tom de voz já sóbrio (sem "destrave seu potencial"); uso de `<details>` nativo no FAQ (acessível, zero JS); único H1; grid mobile já responsivo.

**Problemas identificados:**
- **Posicionamento:** parecia mentoria de produtividade, não metodologia proprietária — nenhuma menção a método, sistema ou módulos estruturados.
- **CTAs:** 6 links `wa.me` espalhados pela página — único canal de contato era WhatsApp.
- **Formulário:** inexistente.
- **Identidade visual:** paleta antiga arquivada (`#0B3D91`/`#2AB7A9`/`#B68A2E`), sem relação com o Kit Oficial mais recente da marca.
- **Marca:** nenhum logotipo — apenas texto estilizado em CSS.
- **SEO:** sem meta description, Open Graph, Twitter Card, canonical, favicon, schema.org, sitemap ou robots.txt.
- **Performance:** fonte carregada via `@import` (bloqueia renderização) em vez de `<link>` com `preconnect`.
- **Acessibilidade:** sem skip-link, sem `aria-live`, foco não customizado.
- **Prova social:** nenhum depoimento.
- **Hierarquia de conteúdo:** "jornada de 4 fases" (modelo de diagnóstico do mentorado) misturada com a metodologia real de 6 etapas, gerando confusão de posicionamento.

---

## 2. Nova estratégia de posicionamento

AlmaLÍDER® deixa de se apresentar como "mentoria de liderança" e passa a se apresentar como **metodologia proprietária de Liderança Consciente** — o **Sistema ALMA®** — com uma jornada estruturada em 6 módulos (Despertar, Conexão, Direção, Comunicação, Desenvolvimento, Sustentabilidade), tese central fixa ("Performance e cuidado com as pessoas não competem") repetida em 3 pontos estratégicos da página (hero, seção de tese, manifesto) para fixação de mensagem. A jornada de 4 fases (Sobrevivência→Legado) do funil comercial foi **removida da página** para não competir com a jornada de 6 módulos — ela continua válida internamente para segmentação de oferta, mas não pertence a este ativo.

---

## 3. Mapa da nova página (14 seções, em ordem)

1. Hero · 2. Problema (dores) · 3. Nova possibilidade (tese) · 4. O que é a AlmaLÍDER® (Sistema ALMA®) · 5. Jornada em 6 módulos (interativa) · 6. Como a mentoria funciona · 7. O que o líder leva · 8. Para quem é / não é · 9. Diferencial (comparação) · 10. Manifesto · 11. Prova social (10 depoimentos reais) · 12. FAQ · 13. CTA final + formulário · 14. Rodapé.

**Nota (2026-08-01):** a seção "Fundadores" (item 10 do briefing original) foi implementada e depois **retirada do ar a pedido da fundadora** — decisão de manter anonimato enquanto o negócio ainda está rodando, antes de associar nomes reais publicamente à empresa. Removida de: seção da página, link do menu, schema.org JSON-LD (campo `founder`), rodapé, e identificação do controlador nas páginas de Política de Privacidade/Termos de Uso (agora identificam apenas "AlmaLÍDER® Mentoria", sem nomes pessoais). Ideia guardada para reativar no futuro — o código-fonte desta seção pode ser recuperado do histórico do git quando for a hora.

---

## 4. Copy

Toda a copy está implementada diretamente no `index.html` (não há uma cópia separada — o código-fonte **é** o documento final). Segue os princípios de [[feedback-cmo-content-framework]]: sem clichês de coach, sem promessa milagrosa, tom direto/elegante/executivo. Frases-chave usadas: manifesto (texto fornecido, verbatim), tese "Performance e cuidado com as pessoas não competem" (3 aparições), headline principal conforme sugerido no briefing.

---

## 5. Design system

| Token | Valor | Uso |
|---|---|---|
| `--navy-deep` | `#0D2747` | fundo escuro dominante (hero, manifesto, CTA final, rodapé) |
| `--navy` | `#17365F` | texto de títulos, botões outline |
| `--navy-mid` | `#274C77` | acentos secundários |
| `--gold` | `#D6A84B` | destaque (CTAs-chave, números, ícones) — nunca como fundo de área grande |
| `--gold-light` | `#E8C66A` | hover states, texto dourado sobre navy |
| `--ivory` | `#F7F2E8` | fundo claro alternado (nunca branco chapado) |
| `--white` | `#FFFFFF` | cartões, contraste |
| `--gray` (`--gray`) | `#4E5968` | texto de apoio |

**Tipografia:** Cormorant Garamond (itálico, editorial) para títulos · Manrope (sans-serif) para corpo/interface. Duas famílias, como solicitado.

**Espaçamento:** escala fluida via `clamp()` (`--space-xs` a `--space-xl`), responsiva sem media queries adicionais.

**Componentes:** `.btn-gold` (CTA primário, uso restrito aos 2 pontos de maior conversão), `.btn-outline-navy`/`.btn-outline-ivory` (CTAs secundários), `.module` (acordeão de módulo, usa `<details>` nativo), `.pillar-card`, `.fit-card`, `.compare-card`, `.founder-card`, `.form-card`. Todos com `border-radius` consistente (10/18/28px) e sombras suaves (`--shadow-card`, `--shadow-soft`).

**Estados de interação:** foco visível customizado (`outline: 3px solid var(--gold)`), hover com `translateY(-2px)`, `prefers-reduced-motion` respeitado em toda a página (desliga scroll suave e reveal).

---

## 6–13. Implementação

Página construída e testada (desktop + mobile) em `index.html`. Inclui: HTML semântico com landmarks, H1 único, hierarquia H2/H3 correta, meta description + Open Graph + Twitter Card + canonical, favicon (SVG inline temporário + referência a `assets/favicon.png`), JSON-LD (`Organization`, `Service`, `FAQPage`), `robots.txt`, `sitemap.xml`, formulário com labels/`aria-live`/honeypot anti-spam, navegação por teclado com foco visível, menu mobile via checkbox-hack (funciona sem JS), JS mínimo (~120 linhas: reveal on scroll, voltar ao topo, tracking hooks, lógica do formulário) carregado no fim do `<body>`.

**WhatsApp:** removido por completo — nenhum link `wa.me`, botão flutuante, ícone ou script relacionado restou no código. Único canal de contato é e-mail, via formulário na seção `#contato` ou `mailto:` direto.

---

## 14. Informações que ainda precisam ser fornecidas

**Resolvido:** e-mail oficial (`almalidermentoria@gmail.com`, preenchido em todas as ~10 ocorrências: JSON-LD, CTA final, rodapé, formulário/JS, política de privacidade, termos de uso), datas de publicação (1 de agosto de 2026), prazo de resposta do formulário (até 2 dias úteis), política de privacidade/termos reescritos com conteúdo LGPD completo (base legal, prazos de retenção definidos, direitos do titular). Ver Seção 14-A abaixo para o racional jurídico.

**Também resolvido:** formulário totalmente conectado. Conta Formspree criada por vocês (`Alma Lider Mentoria`, e-mail verificado), formulário "Contato Landing Page AlmaLIDER" criado com destino `almalidermentoria@gmail.com`, endpoint `https://formspree.io/f/xzdnlewp` colado em `FORM_ENDPOINT` no `index.html`, e **testado de ponta a ponta**. Dez depoimentos reais de mentorados (coletados via WhatsApp, autorizados para uso de nome e cargo) publicados na Seção 11 — cada um com citação de destaque + história completa expansível.

**Anonimato dos fundadores (2026-08-01):** a pedido da fundadora, removida toda associação pública dos nomes reais (Rodrigo Pacheco / Patrícia Novais) à empresa — seção "Fundadores", `founder` no schema.org, rodapé, e identificação do controlador na Política de Privacidade/Termos agora usam apenas "AlmaLÍDER® Mentoria". Guardado para reativar quando decidirem.

Ainda pendente — são dados que não posso inferir nem inventar:

| Placeholder no código | O que fazer |
|---|---|
| `[INSERIR CNPJ, caso a operação venha a ser formalizada como pessoa jurídica]` (rodapé do site + política de privacidade + termos de uso) | Preencher se/quando existir CNPJ. Combinado que vão aguardar a empresa "rodar" antes de abrir — ver framework em 14-B. |

### 14-A. Racional jurídico (LGPD) — política de privacidade

Decisões tomadas para fechar a política, com a ressalva de que **isto não substitui a validação de um advogado inscrito na OAB** antes da publicação definitiva (deixei essa ressalva também no topo do próprio documento):

- **Identificação do controlador:** sem CNPJ e sem nomes pessoais (por pedido de anonimato), a política identifica apenas a marca "AlmaLÍDER® Mentoria" com o e-mail oficial como canal de contato. Isso é uma identificação mais fraca do que nomear pessoa física ou jurídica — é o trade-off aceito em troca do anonimato; revisar com um advogado se isso é suficiente para o volume de dados que o formulário vier a coletar.
- **Encarregado (DPO):** a LGPD não exige um DPO dedicado para operações deste porte, apenas um canal de contato claro — usei o próprio e-mail oficial para isso.
- **Prazo de retenção — minha recomendação, já implementada:**
  - **Contatos não convertidos (formulário):** 24 meses após o último contato, depois eliminados/anonimizados automaticamente. Prazo curto o suficiente para respeitar o princípio da necessidade (art. 6º, III) e longo o suficiente para reengajar um lead que ficou "pensando" por alguns meses.
  - **Mentorados com contrato firmado:** durante a mentoria + 5 anos após o encerramento — alinhado à prescrição civil/consumerista comum no Brasil e à guarda usual de documentos fiscais. Se a AlmaLÍDER® formalizar CNPJ e passar a emitir nota fiscal, vale revisar esse número junto ao contador.
- **Base legal:** consentimento (art. 7º, I) para o preenchimento do formulário via checkbox; legítimo interesse (art. 7º, IX) para responder a um contato que o próprio titular iniciou; execução de contrato (art. 7º, V) para dados de mentorados efetivos.
- **Transferência internacional:** a Formspree (fornecedor escolhido) hospeda dados fora do Brasil — a política já nomeia o fornecedor e cita a conformidade dele com o GDPR como a garantia equivalente exigida pelo art. 33 da LGPD.
- **Direitos do titular:** prazo de resposta de 15 dias (referência usual da LGPD) e menção explícita ao direito de peticionar à ANPD.

### 14-B. CNPJ — framework de decisão (não uma decisão minha)

Isto é societário/fiscal, então cabe a vocês e a um contador fecharem — mas o que já sabemos do negócio simplifica a escolha:

- **MEI está fora de cogitação:** Rodrigo e Patrícia são dois sócios operando juntos, e MEI só permite um titular. Se formalizar, o caminho natural é uma **Sociedade Limitada (LTDA)** tributada pelo Simples Nacional.
- **A favor de formalizar logo:** o ICP já inclui donos de negócio comprando para suas equipes e "Programas de Desenvolvimento de Lideranças" para empresas — vendas B2B normalmente exigem nota fiscal para o comprador lançar como despesa; carga tributária de PJ no Simples tende a ser menor que pessoa física (até 27,5% de IRPF + INSS via recibo); abre porta para conta PJ, Ads pago como empresa, e reforça o posicionamento premium.
- **A favor de esperar:** custo de contador mensal + taxa de abertura só compensam quando o faturamento recorrente justificar o overhead.
- **Minha leitura:** dado o quanto a marca já está investindo em posicionamento premium e o quanto a oferta já mira empresas, faz sentido abrir a LTDA antes da primeira venda B2B relevante, para não perder negociação por falta de nota fiscal — mas a estrutura exata (Anexo do Simples, CNAE, pró-labore) precisa de um contador.

---

## 15. Arquivos de imagem/marca pendentes

- **Logo oficial — resolvido (2026-08-01), em duas etapas.** O arquivo já estava salvo em `~/Desktop/Alma Lider/Logo azul.png` (encontrado por busca no disco). Primeira correção: o PNG original tinha o selo sobre fundo quadrado **branco**, visível como caixa branca em qualquer seção não-navy — corrigido preenchendo com navy sólido (`#0D2747`). Segunda correção, a pedido da fundadora: mesmo o fundo navy sólido aparecia como um retângulo visível contra o gradiente do hero. Solução final: fundo **transparente** (flood-fill a partir das bordas, preservando texto branco "alma" e brilho interno intactos) + um brilho dourado radial via CSS (`radial-gradient` + `blur`) atrás do selo no hero, que se funde de forma homogênea com o fundo em vez de depender da cor do arquivo. Asset final: `assets/logo-almalider.png` (700×700, transparente) + `assets/favicon.png`. Versões intermediárias preservadas em `~/Desktop/Alma Lider/` (`Logo azul (fundo navy).png`, `Logo azul (fundo transparente).png`), original nunca sobrescrito.
- **Fotos dos fundadores** — não serão usadas por enquanto (decisão de manter anonimato até a empresa "rodar" um pouco mais). A seção que as usaria foi removida do site.
- **`assets/og-image.jpg`** — ideal ter um banner dedicado 1200×630px para compartilhamento em redes sociais; por ora, o próprio selo da marca é usado como imagem de compartilhamento.

---

## 16. Checklist final de publicação

- [x] E-mail oficial preenchido em todo o código (`almalidermentoria@gmail.com`)
- [x] Política de Privacidade e Termos de Uso com conteúdo LGPD completo, datados
- [x] Formulário conectado à Formspree (`https://formspree.io/f/xzdnlewp`) e testado de ponta a ponta
- [x] Logo oficial otimizado e aplicado (`assets/logo-almalider.jpg`, `assets/favicon.png`), fundo branco removido
- [ ] Preencher CNPJ (se/quando existir) ou manter a identificação por nome dos fundadores
- [ ] Revisão por advogado da Política de Privacidade / Termos de Uso antes da publicação definitiva
- [ ] Rodar Lighthouse (Performance/SEO/Acessibilidade/Best Practices) antes do deploy final
- [ ] `git add` + commit + `git push` para publicar no GitHub Pages (**não fiz isso — aguardando sua confirmação**, é uma ação que afeta o site em produção)
- [ ] Verificar renderização do Open Graph com o link real (ex: via debugger do Facebook/LinkedIn) depois de publicado

---

## 17. Sugestões de teste A/B

1. **Headline:** "Resultados sustentáveis começam pela forma como você lidera." vs. "Performance e cuidado com as pessoas não competem." como H1 direto.
2. **CTA primário:** "Quero conversar sobre minha liderança" vs. "Quero iniciar minha jornada AlmaLÍDER®".
3. **Ordem de seções:** Jornada em 6 módulos logo após o Hero (método primeiro) vs. posição atual (problema→tese→método).
4. **Formulário:** campo "principal desafio" como textarea livre (atual) vs. como seleção de chips pré-definidos (mais rápido de preencher, menos qualificado).
5. **Apresentação do método:** cards expansíveis (atual) vs. uma trilha horizontal com scroll-snap e progresso visual.

---

## 18. Resumo das mudanças

Reconstrução completa da landing page: nova identidade visual (paleta navy/dourado/marfim conforme briefing), novo posicionamento como metodologia proprietária (Sistema ALMA®, 6 módulos), 15 seções novas ou reescritas, remoção total do WhatsApp, formulário de contato funcional por e-mail (com fallback automático), SEO técnico completo (meta tags, Open Graph, schema.org, sitemap, robots.txt), acessibilidade (labels, foco visível, `aria-live`, navegação por teclado, `prefers-reduced-motion`), performance (fontes com `preconnect`, zero imagens pesadas, JS mínimo), páginas de Política de Privacidade e Termos de Uso criadas do zero, e o logotipo oficial (recebido durante a sessão) já cabeado em 4 pontos do site — faltando apenas o arquivo em disco para aparecer automaticamente.
