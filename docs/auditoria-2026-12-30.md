# Auditoria completa — Calculadora de Fibra Óptica

**Data:** 30 de dezembro de 2026 · **Escopo:** aplicativo publicado (12 a 288 FO, padrões ABNT / ANATEL e TIA/EIA-598), código-fonte, PWA/offline, acessibilidade, performance, segurança/privacidade e documentação do repositório.
**Método:** leitura integral do código, oráculo independente de cálculo/cores, renderizações simuladas de todas as combinações cabo × construção × padrão × aba × modo, conferência de sintaxe e de arquivos. **Nenhum código foi alterado nesta auditoria** — achados aguardam aprovação do autor.

## Veredito

Ferramenta correta, coerente e bem acabada para campo. **Nenhum P0** (nenhum erro de cálculo, cor ou identificação). Os achados restantes são de validação em aparelho real, cobertura de contagens/construções e polimento.

## O que foi verificado

- **Cálculos e cores:** 6.854 verificações de oráculo (8 cabos × construções de 12/24/36 × 2 padrões): tubo, posição, inversa exata, faixas, cores de fibra e de tubo e marcadores — 0 erros. Exemplo fibra 215 = tubo 18, 11ª, conferido nos dois padrões.
- **Padrões:** ABNT / ANATEL com sequência brasileira do Ato nº 957/2018 e tubos piloto Verde / direcional Amarelo / demais Branco (288 com piloto/direcional por coroa, sem marcador presumido); TIA/EIA-598 com sequência internacional em fibras e tubos (288 tubos 13–24 com traço/anel, tubo 20 Preto amarelo/branco com ambiguidade declarada). Comparação direta presente na tabela mestra.
- **Construções:** seletor por fabricante (12: 1×12/6×2; 24: 4×6/1×24/2×12; 36: 6×6/3×12; 48–288: 12/tubo), coerente em busca, diagrama, grade, tabela, salvos, estado e link direto; links e salvos antigos migram.
- **UX/celular:** alvos de toque ≥44px, seletor de cabos 4×2 no celular e 8 em linha no PC, busca por cores com limite e “Mostrar todas”, copiar resultado, imprimir tabela, anterior/próxima, reiniciar e limpar com confirmação que desarma.
- **Acessibilidade:** foco restaurado após renderizar, `aria-live` no resultado, abas com semântica de tablist e setas, tabela mestra semântica, contraste reforçado, entrada validada e escapada.
- **Performance:** página única de ~71 KB, zero dependências externas, sem fontes/CDN; ícones leves.
- **Offline/PWA:** manifesto válido, service worker cache-first com atualização em segundo plano, ícones 192/512/SVG, theme-color claro/escuro, metadados de compartilhamento (og/twitter/canonical).
- **Segurança/privacidade:** sem conta, sem servidor, sem coleta; dados só no `localStorage` do aparelho, validados ao carregar; entrada do usuário escapada (sem injeção de HTML). Repositório e site públicos por decisão do autor (30/12/2026) — código-fonte visível, como em qualquer site estático.
- **Documentação:** README profissional e esta auditoria adicionados ao repositório em 30/12/2026.

## P1 — vale fazer

1. **Validação no aparelho real.** Layout e toque foram conferidos por cálculo de larguras e renderização simulada, não no Galaxy do autor nem em navegador visual: conferir seletores, diagrama do 288, grade, instalação PWA e abertura offline após primeira visita.
2. **Link público atualizado.** Na data desta auditoria, o GitHub Pages ainda servia a versão anterior (288/144 FO) por atraso de deploy/cache, embora a `main` já contivesse a versão nova — confirmar o título “12 a 288 FO” no link público e, se persistir, revisar a configuração do Pages.
3. **Cobertura de contagens comuns.** Faltam 6, 120 e 216 FO (e, em menor prioridade, 2/4/8 FO e referência ao drop 1 FO), comuns em planta brasileira.
4. **Variante microcabo.** 96/144 FO de microcabo soprado podem usar 24 fibras/tubo (Lightera) e tubos de enchimento (Intelbras) — hoje só a construção clássica 12/tubo está disponível nesses cabos.

## P2 — polimento e futuro

- Modo interno tight (subunidades numeradas), OPGW (tubo único com anéis) e ribbon/rollable (fita × posição, até 864 FO já implantado no Brasil) — só com demanda de campo.
- Cartões de referência didática: drop 1 FO e submarino em pares (fora do modelo tubo/posição).
- Notas por família de cabo (AS/ASU, DD, DDR/ARD, DE, drop, interno, microcabo): mesma conta, aplicação diferente.
- Descrição e tópicos (topics) do repositório no GitHub e licença — dependem de decisão/configuração do autor; a rota de publicação atual não altera metadados do repositório.
- Capturas de tela no README após validação no aparelho.

## Limites desta auditoria

Auditoria estática + execução da lógica e renderização simulada; não executada no Galaxy do autor nem em navegador visual real. Tabelas de construção/cor seguem as fontes citadas no README e a tabela de campo do autor; conferência física final é sempre no cabo real e na ficha do fabricante/lote. Contagens/construções de fabricantes variam por linha e encomenda.

## Correções aplicadas — 30 de dezembro de 2026 (P1 + P2 aprovados pelo autor)

- **P1 cobertura:** acrescentados **6 FO** (3×2 ABNT / 1×6 tubo único), **120 FO** (10×12) e **216 FO** (18×12; no TIA/EIA-598 tubos 13–18 com traço/anel e filtro de traço na busca por cores). Ordem crescente: 6, 12, 24, 36, 48, 72, 96, 120, 144, 216, 288 FO.
- **P1 microcabo:** variantes **96 FO = 4×24** e **144 FO = 6×24** (Lightera CFOA-DMD-S, fibras 13–24 com anel/listra) como seletor ao lado do clássico 8×12/12×12; **tubos de enchimento** declarados nas notas (Intelbras DMD 48 = 4+8, 72 = 6+6, 144 = 12+0). Salvos antigos de 96/144 migram para a construção clássica; links diretos antigos continuam aceitos.
- **P2 referência:** notas por família de cabo (AS/ASU, DD, DDR/ARD, DE, drop, interno, microcabo) e cartões didáticos sem cálculo — drop 1 FO, submarino em pares, interno tight (subunidades numeradas), OPGW e ribbon/rollable (até 864 FO no Brasil) — na aba Tabela mestra.
- **P2 repositório:** descrição/topics e licença não alterados nesta rota (licença continua a definir pelo autor, não inventada).
- **Verificação:** oráculo independente com **7.020 verificações, 0 erros** (11 cabos × construções × 2 padrões: tubo, posição, inversa, cores e marcadores), 432 renderizações simuladas sem `undefined`/`NaN`, links diretos novos/antigos/inválidos e migração de salvos testados; larguras de botão calculadas ≥44px de 320px ao PC (11 botões: grade 4 colunas no celular, 11 em linha no PC).
- **Pendentes:** validação no Galaxy do autor (layout/toque/instalação/offline) e confirmação do link público atualizado após o deploy do Pages; capturas de tela no README após essa validação.
