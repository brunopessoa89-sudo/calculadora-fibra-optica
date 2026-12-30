# Calculadora de Fibra Óptica — 6 a 288 FO

Ferramenta de campo, gratuita e sem conta, para identificar **tubo, posição e cores** de fibras ópticas em cabos de **6, 12, 24, 36, 48, 72, 96, 120, 144, 216 e 288 FO**, nos padrões **ABNT / ANATEL** e **TIA/EIA-598**.

**Acesse:** https://brunopessoa89-sudo.github.io/calculadora-fibra-optica/

> Depois da primeira abertura com internet, a calculadora pode ser instalada no celular e funciona **offline** — pensada para uso em campo, em poste, caixa de emenda e POP, mesmo sem sinal.

---

## O que ela faz

- **Identificar pelo número da fibra** — informe o número (ex.: fibra 215 no cabo 288 FO) e veja tubo, posição dentro do tubo e cores nos dois padrões, com o cálculo comentado passo a passo.
- **Identificar por tubo + posição** — caminho inverso: dado o tubo e a posição, encontra o número da fibra.
- **Identificar pelas cores** — busca pela cor do tubo e/ou da fibra, com filtro de traço/anel nos tubos repetidos do 288 FO (padrão TIA/EIA-598).
- **Seção e grade** — diagrama circular da seção do cabo (coroas de tubos clicáveis, com selos **P** piloto e **D** direcional no padrão ABNT / ANATEL) e grade completa de tubos × fibras.
- **Tabela mestra** — tabela de todos os tubos com as cores nos dois padrões, observações de campo, **comparação direta** ABNT / ANATEL × TIA/EIA-598 (fibras 1–12 e tubos loose 1–12), notas por **família de cabo** (AS/ASU, DD, DDR/ARD, DE, drop, interno, microcabo) e **cartões de referência** fora do cálculo tubo × posição (drop 1 FO, submarino em pares, interno tight, OPGW e ribbon). Imprimível.
- **Salvos** — favoritos e histórico de consultas, separados por cabo e construção, guardados no próprio aparelho.
- **Link direto por fibra** — o endereço carrega cabo, construção, padrão e fibra (ex.: `#288-tia-215`, `#36-6x6-abnt-25`), para compartilhar ou favoritar uma identificação exata. Botão de copiar o resultado com o link.
- **Anterior / próxima fibra**, estado de trabalho persistido (cabo, construção, padrão, aba e fibra sobrevivem ao recarregamento), tema claro/escuro automático.

## Cabos e construções

A mesma contagem pode ter construções diferentes conforme o fabricante — por isso a construção é um **seletor**, nunca presumida só pela contagem:

| Cabo | Construções disponíveis |
|---|---|
| 6 FO | **3 × 2** (ABNT multitubo) ou **1 × 6** tubo único (drop/ASU) |
| 12 FO | **1 tubo × 12 fibras** (campo/drop/ASU) ou **6 tubos × 2 fibras** (ABNT multitubo) |
| 24 FO | **4 × 6** (ABNT), **1 × 24** tubo central/ASU (cores 13–24 repetidas com anel/listra) ou **2 × 12** |
| 36 FO | **6 × 6** (linhas ABNT — Furukawa/Lightera e Prysmian Brasil) ou **3 × 12** (linhas internacionais — CommScope e Belden) |
| 48 FO | 4 × 12 |
| 72 FO | 6 × 12 |
| 96 FO | **8 × 12** (multitubo clássico) ou **4 × 24** (microcabo soprado, fibras 13–24 com anel/listra) |
| 120 FO | 10 × 12 |
| 144 FO | **12 × 12** (multitubo clássico; também microcabo Intelbras DMD sem enchimento) ou **6 × 24** (microcabo soprado Lightera, fibras 13–24 com anel/listra) |
| 216 FO | 18 × 12 (no TIA/EIA-598, tubos 13–18 repetem as cores com traço/anel) |
| 288 FO | 24 × 12 (coroas físicas 9 + 15 tubos) |

Microcabos podem trazer **tubos de enchimento** sem fibra (ex.: Intelbras DMD 48 FO = 4 tubos com fibra + 8 de enchimento; 72 FO = 6 + 6; 144 FO = 12 + 0) — tubo de enchimento não entra na contagem e está declarado nas notas da interface.

Regra ABNT multitubo confirmada em fichas de fabricantes no Brasil: 2–12 FO = 2 fibras/tubo; 18–36 FO = 6/tubo; 48–288 FO = 12/tubo. Variantes de fabricante aparecem como seletor ou nota na interface — **confira sempre a gravação do cabo e a ficha do fabricante/lote antes de identificar**.

## Padrões de cores

### Padrão ABNT / ANATEL

Sequência brasileira de identificação das 12 fibras (regulamento técnico da ANATEL, **Ato nº 957/2018**):

| Fibra | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Cor | Verde | Amarelo | Branco | Azul | Vermelho | Violeta | Marrom | Rosa | Preto | Cinza | Laranja | Aqua |

**Tubos loose:** tubo 1 **Verde (piloto)**, tubo 2 **Amarelo (direcional)**, tubos 3–12 **Branco**, identificados por contagem a partir do piloto no sentido do direcional. No 288 FO, piloto/direcional se repetem em cada coroa física (tubos 01/02 na interna, 10/11 na externa) e os demais tubos são brancos, sem marcador presumido — anéis só se o fabricante aplicar.

### Padrão TIA/EIA-598

Sequência internacional, aplicada a fibras **e** tubos:

| Fibra/tubo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Cor | Azul | Laranja | Verde | Marrom | Cinza | Branco | Vermelho | Preto | Amarelo | Violeta | Rosa | Aqua |

No 288 FO, os tubos 13–24 repetem as cores dos tubos 1–12 com traço/anel (amarelo/branco no tubo 20, Preto — ambiguidade declarada na interface: confira no cabo real).

> As duas sequências são **diferentes** — não confunda ABNT/ANATEL com TIA/EIA-598. A aba **Tabela mestra** traz a comparação direta, fibra a fibra e tubo a tubo.

## Como usar

1. Abra o link público (ou o ícone instalado no celular).
2. Escolha o **cabo** (6 a 288 FO) e, quando houver, a **construção** do fabricante.
3. Escolha o **padrão de cores** do cabo em mãos: ABNT / ANATEL ou TIA/EIA-598.
4. Na aba **Identificar**, busque pelo número da fibra, por tubo + posição ou pelas cores.
5. Confira o resultado nos dois cartões de padrão e o cálculo comentado; use **Anterior/Próxima**, favorite ou copie o resultado com link direto.
6. Para visão completa, use **Seção e grade** (diagrama clicável) e **Tabela mestra** (imprimível).

**Exemplo:** fibra **215** no cabo 288 FO = **tubo 18, 11ª fibra**. No ABNT / ANATEL: tubo Branco da coroa externa, fibra Laranja. No TIA/EIA-598: tubo Branco com traço preto, fibra Rosa.

## Instalação e uso offline (PWA)

- **Android/Chrome:** abra o link → menu ⋮ → “Instalar app” / “Adicionar à tela inicial”.
- **iPhone/Safari:** abra o link → Compartilhar → “Adicionar à Tela de Início”.
- Após a primeira abertura com internet, o aplicativo abre e calcula **sem conexão** (service worker com cache dos arquivos). Favoritos, histórico e estado ficam salvos no aparelho.

## Tecnologia e estrutura

Site estático, **sem dependências externas** (sem fontes, CDN ou bibliotecas), sem conta, sem servidor e sem coleta de dados: tudo roda no navegador e os salvos ficam no `localStorage` do aparelho.

| Arquivo | Papel |
|---|---|
| `index.html` | Aplicativo completo: interface, cálculos, padrões de cores, diagrama, grade, tabela e salvos |
| `manifest.webmanifest` | Manifesto PWA (nome, ícones, instalação) |
| `sw.js` | Service worker — cache offline dos arquivos |
| `icon.svg`, `icon-192.png`, `icon-512.png` | Ícones do aplicativo |
| `docs/auditoria-2026-12-30.md` | Auditoria técnica completa, achados priorizados e roadmap |

Publicação via **GitHub Pages** a partir da branch `main`.

## Fontes e normas de referência

- ANATEL — regulamento técnico, Ato nº 957/2018 (sequência brasileira de cores).
- ABNT NBR 14160 (aéreo autossustentado), NBR 14566 (duto/espinado), NBR 14773/14774 (antirroedor), NBR 15596 (acesso ao assinante/drop), NBR 16608 (microcabo).
- Fichas técnicas de fabricantes com operação no Brasil: Furukawa/Lightera, Prysmian Brasil, Intelbras/FiberHome, Fibracem, Cablena; linhas internacionais CommScope e Belden para a construção 36 FO = 3×12.

## Limitações conhecidas

- A calculadora identifica tubo/posição/cores; ela **não substitui** a conferência da gravação do cabo, da ficha do fabricante/lote e do cabo real — construções e marcações variam por linha de produto.
- Fora do cálculo tubo × posição, apenas como referência didática na tabela mestra: drop 1 FO, submarino em pares, interno tight (subunidades numeradas), OPGW e ribbon de alta densidade. Contagens 2/4/8 FO ainda não incluídas.
- Favoritos/histórico são locais ao aparelho e ao navegador; não sincronizam entre dispositivos.
- Repositório e site são públicos nesta versão.

## Roadmap / melhorias identificadas

Ver a auditoria completa em [`docs/auditoria-2026-12-30.md`](docs/auditoria-2026-12-30.md): achados priorizados (P0/P1/P2), verificações executadas e próximos passos sugeridos — As correções P1/P2 aprovadas em 30/12/2026 foram aplicadas: contagens 6, 120 e 216 FO, variante microcabo 96/144 com 24 fibras/tubo e tubos de enchimento declarados, notas por família de cabo e cartões de referência (drop 1 FO, submarino, interno tight, OPGW, ribbon). Restam validação no aparelho do autor e itens futuros da auditoria (2/4/8 FO, capturas de tela).

## Licença

A definir pelo autor. Até lá, todos os direitos reservados.
