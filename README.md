# fitcli · TP1 e TP2 de ALPCD 2026/27 · Grupo 4

## Elementos do grupo

| Nome | N.º de aluno |
|---|---|
| Tiago Correia | A114093 |
| Tomás Fernandes | A111541 |
| Cristiano Azevedo | A114444 |

CLI em Python para explorar a API pública [wger](https://wger.de/api/v2/) (exercícios, músculos, equipamento).
Usa `requests` (pedidos à API), `re` (limpeza e análise de texto) e `typer` (a linha de comandos).

No TP2 a mesma CLI passa a fazer web scraping do [strengthlevel.com](https://strengthlevel.com/strength-standards)
com `beautifulsoup4`, e junta esses dados de força aos exercícios da wger.

## Instalar

```
pip install -r requirements.txt
```

## Comandos

| Alínea | Comando | O que faz |
|---|---|---|
| a) | `python fitcli.py top 10` | Os 10 exercícios mais recentes (nome, categoria, equipamento, músculos), em JSON |
| b) | `python fitcli.py search biceps 5` | Exercícios de um músculo **ou** de uma categoria |
| b) | `python fitcli.py search biceps 5 -c arms` | Músculo **e** categoria ao mesmo tempo |
| c) | `python fitcli.py type 91` | Tipo de esforço: `compound`, `isolated`, `cardio` ou `other` |
| d) | `python fitcli.py equipment chest` | Menções a equipamento nas descrições de uma categoria, da mais frequente para a menos |
| e) | `python fitcli.py workout biceps,back compound 5` | Plano de treino por grupo muscular |
| e) | `python fitcli.py workout chest,shoulders isolated 3 --csv treino.csv` | O mesmo, exportado para CSV (separador `;`, abre direto no Excel) |
| extra | `python fitcli.py grupos` | Lista os músculos e as categorias aceites |

### TP2 (web scraping do strengthlevel.com)

| Alínea | Comando | O que faz |
|---|---|---|
| a) | `python fitcli.py indice` | Índice dos exercícios do site (`slug`, `name`, `equipment`), 64 no total |
| a) | `python fitcli.py indice -e dumbbell` | Só os de um equipamento (barbell, bodyweight, dumbbell, machine, cable) |

`python fitcli.py --help` e `python fitcli.py <comando> --help` mostram a ajuda.

## Boas práticas da API

- Cabeçalho `User-Agent` identificativo em todos os pedidos.
- O código de estado é verificado: um 404 e os outros erros dão uma mensagem clara, sem rebentar o programa.
- Paginação: segue-se o campo `next` até ao fim, mas só enquanto são precisos mais resultados.
- `language=2` (inglês), e ignoram-se os exercícios que não têm tradução inglesa.

## Como o `type` decide

Não há tipo de esforço na API, por isso é inferido com expressões regulares, por esta ordem:
categoria Cardio ou palavra de cardio no nome → `cardio`; alongamento, yoga ou posição estática → `other`;
palavra de exercício isolado (curl, raise, extension…) → `isolated`; palavra de composto (squat, press, row…) → `compound`;
depois o número de músculos (3 ou mais → `compound`, 1 → `isolated`); por fim as mesmas palavras na descrição.

## TP2: como funciona o scraping

Segue os passos da aula de web scraping: `requests.get` → `raise_for_status()` → `BeautifulSoup(r.text, "lxml")`
→ `find` / `find_all` → limpar com `re` → guardar em JSON.

- **Boas práticas:** antes de começar vê-se no `robots.txt` do site (com `urllib.robotparser`) se a página pode
  ser lida; todos os pedidos levam um `User-Agent` identificativo, usam `raise_for_status()` e esperam 1 segundo
  (`time.sleep(1)`). As páginas já lidas ficam guardadas em `cache_strengthlevel.json`, para não as pedir outra vez.
- **a) índice:** na página principal há um `<div class="content">` com um `<h3>` por equipamento e uma lista `<ul>`
  para cada um. Junta-se o 1.º `<h3>` com a 1.ª `<ul>`, o 2.º com a 2.ª, e assim por diante. O `slug` sai do `href`
  com a expressão regular `/strength-standards/([a-z0-9-]+)`.
