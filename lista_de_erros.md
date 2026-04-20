# Lista de Erros — Exercício de Correção de Código

**Ficheiros com erros:** `index_erros.html` e `style_erros.css`  
**Ficheiros corretos (referência):** `index.html` e `style.css`

---

## Erros no ficheiro `index_erros.html`

Os erros estão organizados por tipo: **sintaxe** (código mal formado que o browser não consegue interpretar corretamente) e **semântica** (código sintaticamente válido, mas que usa elementos de forma incorreta ou sem significado adequado).

---

### Erros de Sintaxe HTML

| # | Linha (aprox.) | Descrição do Erro | Código com Erro | Correção |
|---|---|---|---|---|
| 1 | 2 | A tag `<html>` não declara o atributo `lang`, o que impede que leitores de ecrã e motores de busca identifiquem o idioma da página. | `<html>` | `<html lang="pt">` |
| 2 | 6 | A tag `<link>` do CSS não tem a barra de auto-fecho (`/>`), quebrando a consistência do HTML5 e podendo causar problemas em parsers XHTML. | `<link rel="stylesheet" href="style_erros.css">` | `<link rel="stylesheet" href="style_erros.css" />` |
| 3 | 74 | A tag `<p>` dentro do primeiro `.sobre__card` não está fechada (`</p>` em falta), o que faz com que o browser feche automaticamente o parágrafo de forma inesperada, podendo afetar o layout. | `<p>Os monolugares de F1 são...` *(sem `</p>`)* | Adicionar `</p>` no final do parágrafo. |
| 4 | 211 | Uma hiperligação no footer não está fechada: falta a tag `</a>` no primeiro item da lista de navegação. | `<a href="#sobre">Sobre a F1</li>` | `<a href="#sobre">Sobre a F1</a></li>` |

---

### Erros de Semântica HTML

| # | Linha (aprox.) | Descrição do Erro | Código com Erro | Correção |
|---|---|---|---|---|
| 5 | 17 | O cabeçalho da página (`navbar`) usa uma `<div>` em vez de `<header>`, perdendo o significado semântico de cabeçalho de página. O elemento `<header>` comunica aos leitores de ecrã e motores de busca que se trata do topo da página. | `<div class="navbar">` | `<header class="navbar">` (e fechar com `</header>`) |
| 6 | 83 | O título do terceiro cartão "Adrenalina Pura" usa `<h4>` em vez de `<h3>`, quebrando a hierarquia de títulos. Os outros dois cartões usam `<h3>`, pelo que este deve ser consistente. | `<h4>Adrenalina Pura</h4>` | `<h3>Adrenalina Pura</h3>` |
| 7 | 97 | A imagem de destaque não tem atributo `alt`, o que é um erro de acessibilidade grave. Imagens sem `alt` são ignoradas por leitores de ecrã e prejudicam o SEO. | `<img src="..." class="destaque__img" />` | Adicionar `alt="Monolugares de Fórmula 1 da temporada 2024"` |
| 8 | 172 | A imagem do piloto Lewis Hamilton não tem atributo `alt`. Tal como no erro anterior, a ausência de texto alternativo prejudica a acessibilidade e o SEO. | `<img src="...Lewis_Hamilton..." />` | Adicionar `alt="Lewis Hamilton"` |
| 9 | 143 | Nas listas de informação dos circuitos, usa-se `<b>` (negrito visual) em vez de `<strong>` (ênfase semântica com importância). O `<b>` apenas aplica estilo visual sem transmitir significado. | `<b>País:</b>` | `<strong>País:</strong>` (e o mesmo para "Extensão" e "Voltas") |
| 10 | 197 | O campo de email do formulário usa `type="text"` em vez de `type="email"`, o que desativa a validação nativa do browser para endereços de email e não apresenta o teclado de email em dispositivos móveis. | `<input type="text" ...>` | `<input type="email" ...>` |
| 11 | 197 | O `<label>` do formulário não tem o atributo `for` associado ao `id` do campo de input, quebrando a ligação semântica entre a etiqueta e o campo. Isto prejudica a acessibilidade (clicar no label não foca o input). | `<label>Endereço de email</label>` | `<label for="email-input">Endereço de email</label>` |

---

## Resumo dos Erros

| Tipo | Quantidade |
|---|---|
| Erros de Sintaxe HTML | 4 |
| Erros de Semântica HTML | 7 |
| **Total** | **11** |

---

## Notas Pedagógicas

**Sobre erros de sintaxe:** São erros que violam as regras gramaticais do HTML. Embora os browsers modernos tentem corrigir automaticamente alguns destes erros, o comportamento pode ser imprevisível entre browsers diferentes. É sempre boa prática escrever HTML válido.

**Sobre erros de semântica:** São erros mais subtis — o código pode parecer funcionar visualmente, mas usa os elementos de forma incorreta. Os erros semânticos afetam:
- **Acessibilidade** — leitores de ecrã para utilizadores com deficiência visual
- **SEO** — motores de busca interpretam a estrutura da página
- **Manutenção** — código semântico é mais fácil de ler e manter
- **Interoperabilidade** — comportamento consistente entre diferentes dispositivos e browsers

**Ferramenta recomendada para validação:** [W3C Markup Validation Service](https://validator.w3.org/)
