# 🏁 F1 Data Center — 1965 a 2026

Dashboard histórico da Fórmula 1 em Python/Streamlit, com base local em SQLite e
importação pela [Jolpica F1 API](https://api.jolpi.ca/ergast/f1/) (estrutura
compatível com a antiga Ergast API).

O painel **não inventa dados**: campo ausente na fonte fica ausente (`NULL`) no
banco, e a classificação oficial vem dos endpoints de standings — nunca de soma
manual de pontos.

Para as temporadas antigas em que a fonte primária não traz pole position,
volta mais rápida ou a classificação completa, esses dados são complementados
pela **Wikipédia** (pt para premiações de 1972 a 2003, en para o qualifying de
1965 a 2002 e para as voltas rápidas de 1965 a 1971), com URL e data de
importação. A fonte primária sempre tem prioridade.

A base cobre **1965 a 2026** (62 temporadas, 1.041 GPs). A temporada **2026 está
encerrada**: 23 GPs e 6 sprints, com Andrea Kimi Antonelli campeão de pilotos
(442 pontos) e Mercedes campeã de construtores (736 pontos). A classificação
oficial vem dos endpoints de standings — nunca de soma manual.

---

## O que já está pronto

- Importação de **1965 a 2026**: 62 temporadas e **1.041 GPs encerrados**.
- Calendário, circuitos, pilotos e equipes.
- Classificação completa (qualifying) quando disponível na fonte ou
  complementada, e corrida completa (grid, voltas, pontos, status, tempo,
  volta mais rápida).
- **Sprints separadas** dos GPs principais.
- Classificação oficial de pilotos e construtores (final em todas as
  temporadas, 2026 inclusive), com pontos, vitórias, **pódios** e **poles**.
- **Poles e voltas rápidas ausentes na fonte primária (1965–2003)**
  complementadas com proveniência: 1972–2003 pela Wikipédia (pt) e 1965–1971
  pelo infobox do GP na Wikipédia (en). As poles de 1965–1971 vêm do P1 do
  qualifying importado.
- **Qualifying completo de 1965 a 2002**: a primária não traz nenhuma linha em
  1965–1969, 1970–1993 e cobre 15/16 GPs em 1994; cobre 17/17 em 1995, 7/16
  em 1996, 10/17 em 1997, 7/16 em 1998, 3/16 em 1999, 4/17 em 2000, 1/17 em
  2001 e 2/17 em 2002. Todo o restante veio da Wikipédia (en), com `source_url`
  e `fetched_at` por linha. A fonte primária sempre tem prioridade nos GPs que
  cobre.
- Dashboard com abas de Corridas, Campeonato, Pilotos, Equipes, Histórico,
  **Ranking** e Qualidade dos dados.
- **Ranking acumulado do período** (top 10 por vitórias, pódios, corridas,
  poles, voltas rápidas, títulos e pontos), que cresce automaticamente quando
  novas temporadas são importadas.
- **Maiores vencedores por século**: dois top 10 na aba Ranking — século XX
  (1965–1999) e século XXI (2000–2026) — com o circuito onde cada piloto mais
  venceu, aproveitamento (%) e empates explicitados. O painel do século XX
  avisa que o recorte está incompleto (faltam 1950–1964).
- **Vitórias por circuito**: no perfil do piloto (tabela completa por traçado)
  e o top 5 de quem mais venceu em cada circuito, na aba Histórico.
- **Circuitos fora do calendário atual**, calculados pelo calendário importado
  (última edição, número de edições e maior vencedor de cada traçado), sem
  lista manual e sem prever calendário futuro.
- Comparação do piloto com o companheiro de equipe e com **qualquer outro
  piloto da temporada**, com H2H e pontos acumulados.
- Validação automática da base (contagens, campeões, reconciliação de pontos,
  duplicatas, poles, grid, voltas rápidas).
- Exportação CSV das tabelas e **base completa em ZIP** (banco SQLite +
  CSVs + relatório de validação + LEIA-ME).

---

## Como executar no Windows (passo a passo)

### 1. Abrir o terminal na pasta do projeto

```powershell
cd C:\Users\Usuario\Documents\f1-data-center
```

### 2. Criar o ambiente virtual e instalar dependências (só na primeira vez)

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
```

### 3. Importar os dados (só na primeira vez; leva alguns minutos)

```powershell
.\.venv\Scripts\python -m f1dc.ingest
```

> Para as temporadas em que a fonte primária não traz pole ou volta rápida,
> complemente os dados com a Wikipédia:
>
> ```powershell
> .\.venv\Scripts\python -m f1dc.wikipedia --seasons 1965,1966,1967,1968,1969,1970,1971,1972,1973,1974,1975,1976,1977,1978,1979,1980,1981,1982,1983,1984,1990,1991,1992,1993,1994,1995,1996,1997,1998,1999,2000,2001,2002,2003
> ```
>
> Para 1965–1992, alguns pilotos que apenas tentaram a classificação não têm
> cadastro na fonte primária. Antes do complemento de qualifying, rode uma vez
> o script que cadastra apenas nome, nacionalidade e URL desses pilotos e das
> equipes complementares (Coloni, Apollon, Cooper-Ford e BMW; as linhas de
> qualifying gravadas depois mantêm fonte e data):
>
> ```powershell
> .\.venv\Scripts\python scripts\seed_wiki_entities.py
> ```
>
> Para completar o qualifying de 1965 a 2002 (GPs ausentes na fonte primária):
>
> ```powershell
> .\.venv\Scripts\python -m f1dc.wikipedia_qualifying --seasons 1965,1966,1967,1968,1969,1970,1971,1972,1973,1974,1975,1976,1977,1978,1979,1980,1981,1982,1983,1984,1990,1991,1992,1993,1994,1996,1997,1998,1999,2000,2001,2002
> ```

### 4. Abrir o painel

```powershell
.\.venv\Scripts\streamlit run app.py
```

O navegador abre em `http://localhost:8501`.

> Também é possível atualizar os dados pelo botão **🔄 Atualizar 2026 da API**
> na barra lateral do painel (ele reimporta a temporada mais recente).

---

## Comandos úteis

| Ação | Comando |
|---|---|
| Importar tudo | `.\.venv\Scripts\python -m f1dc.ingest` |
| Importar só algumas temporadas | `.\.venv\Scripts\python -m f1dc.ingest --seasons 2024,2025` |
| Cadastrar pilotos/equipes exclusivos da Wikipédia | `.\.venv\Scripts\python scripts\seed_wiki_entities.py` |
| Complementar poles/voltas rápidas | `.\.venv\Scripts\python -m f1dc.wikipedia --seasons 1965,1966,1967,1968,1969,1970,1971,1972,1973,1974,1975,1976,1977,1978,1979,1980,1981,1982,1983,1984,1990,1991,1992,1993,1994,1995,1996,1997,1998,1999,2000,2001,2002,2003` |
| Completar o qualifying de 1965 a 2002 | `.\.venv\Scripts\python -m f1dc.wikipedia_qualifying --seasons 1965,1966,1967,1968,1969,1970,1971,1972,1973,1974,1975,1976,1977,1978,1979,1980,1981,1982,1983,1984,1990,1991,1992,1993,1994,1996,1997,1998,1999,2000,2001,2002` |
| Reimportar uma temporada | `.\.venv\Scripts\python -m f1dc.ingest --seasons 2026` |
| Atualizar + validar + publicar (temporada em andamento) | `.\.venv\Scripts\python scripts\update_season.py --round <etapa>` |
| Validar a base | `.\.venv\Scripts\python -m f1dc.validate` |
| Rodar os testes | `.\.venv\Scripts\python -m pytest -q` |
| Abrir o painel | `.\.venv\Scripts\streamlit run app.py` |

O relatório de validação fica em `data/validation_report.json` e também aparece
na aba **Qualidade dos dados** do painel.

### Temporada 2026 (encerrada)

A temporada 2026 foi encerrada em **07/12/2026**. O banco tem **23 GPs** e
**6 sprints**, e a classificação final veio dos endpoints de standings da
Jolpica:

- campeão de pilotos: **Andrea Kimi Antonelli** (Mercedes), 442 pontos;
- campeão de construtores: **Mercedes**, 736 pontos;
- R23 (Abu Dhabi): vitória de **Max Verstappen** (Red Bull), com Piastri em
  2º e Antonelli em 3º;
- a penalidade de 5s de **Lando Norris** (McLaren) o deixou em 5º na etapa;
  com isso, a **Red Bull** ficou com o 3º lugar dos construtores (485 a 484
  contra a McLaren);
- a McLaren retirou a notificação de intenção de recurso e a classificação
  final da FIA mantém Norris em 5º. Se houver uma decisão posterior em
  contrário (pedido de revisão), reimporte 2026 e valide novamente.

No `f1dc/config.py`, `IN_PROGRESS_SEASONS`, `IN_PROGRESS_CALENDAR_RACES`,
`IN_PROGRESS_CALENDAR_SPRINTS` e `CLINCHED_CHAMPIONS` estão vazios, e 2026
entrou em `EXPECTED_RACES`, `EXPECTED_SPRINTS` e `EXPECTED_CHAMPIONS`.

Para uma futura temporada em andamento, adicione o ano a `IN_PROGRESS_SEASONS`
e aos calendários previstos, use `CLINCHED_CHAMPIONS` para títulos matemáticos
e, ao encerrar, rode `scripts/finalize_season.py`.

### Reimportação e validação de uma temporada

Para reimportar uma temporada (por exemplo, depois de uma correção na fonte),
rode os dois comandos abaixo na pasta do projeto:

```powershell
.\.venv\Scripts\python -m f1dc.ingest --seasons 2026
.\.venv\Scripts\python -m f1dc.validate
```

O que acontece:

- a importação **regrava** a temporada sem duplicar registros (as etapas já
  importadas são substituídas, não somadas);
- etapas do calendário que **ainda não aconteceram** são ignoradas com o aviso
  `sem resultado na fonte; etapa ainda não realizada, ignorada` — não geram
  erro;
- a validação mostra quantos GPs da temporada já estão concluídos
  (por exemplo, `2026: 23 de 23 GPs concluídos`);
- **reinicie o painel** depois da importação: os dados são lidos do SQLite e o
  cache do Streamlit não expira sozinho.

Se preferir testar antes de gravar na base real, use uma cópia com `--db`:

```powershell
Copy-Item data\f1.db $env:TEMP\f1_teste.db
.\.venv\Scripts\python -m f1dc.ingest --seasons 2026 --db $env:TEMP\f1_teste.db
```

> **Atenção:** reimportar **1965 a 2003** apaga o qualifying e as premiações
> complementares daquelas temporadas. Nesse caso, depois do `f1dc.ingest` rode
> `scripts\seed_wiki_entities.py`,
> `f1dc.wikipedia_qualifying --seasons 1965,1966,1967,1968,1969,1970,1971,1972,1973,1974,1975,1976,1977,1978,1979,1980,1981,1982,1983,1984,1990,1991,1992,1993,1994,1996,1997,1998,1999,2000,2001,2002`
> e `f1dc.wikipedia --seasons 1965,1966,1967,1968,1969,1970,1971,1972,1973,1974,1975,1976,1977,1978,1979,1980,1981,1982,1983,1984,1990,1991,1992,1993,1994,1995,1996,1997,1998,1999,2000,2001,2002,2003`.
> Para 2026 isso não se aplica, porque não há dados complementares da Wikipédia
> nessa temporada.

### Automação da temporada 2026 (concluída)

As tarefas `Atualiza2026-R21-LasVegas`, `Atualiza2026-R22-Qatar`,
`Atualiza2026-R23-AbuDhabi` e `Fecha2026` cumpriram o calendário de 2026 e
foram desativadas após o encerramento. O histórico fica em
`logs/update_season.log` e `logs/finalize_season.log`.

O script `scripts/update_season.py` continua disponível para futuras
temporadas em andamento: ele espera o resultado na Jolpica, reimporta a
temporada, valida, faz `wal_checkpoint(TRUNCATE)`, commita e publica. É
idempotente: se nada mudou, encerra sem criar commit.

### Encerramento oficial de 2026 (concluído)

O encerramento foi executado em **07/12/2026 (00:54 UTC)** pelo
`scripts/finalize_season.py`, depois de `update_season.py --round 23`. O script
conferiu na Jolpica as 23 etapas, as 6 sprints, o resultado da R23, os
standings finais e os campeões Antonelli/Mercedes. Em seguida:

- atualizou `f1dc/config.py` (removeu 2026 de `IN_PROGRESS_SEASONS` e
  `CLINCHED_CHAMPIONS` e acrescentou 2026 às expectativas de temporada
  encerrada);
- reimportou 2026, validou a base (**19/19**), fez `wal_checkpoint(TRUNCATE)`,
  commit e push (commits `389aecf` e `9e2e541`);
- regenerou `exports/f1_data_center_1970_2026.zip` (3.220.800 bytes).

Para auditar o fechamento:

```powershell
.\.venv\Scripts\python scripts\finalize_season.py --check-only
Get-Content logs\finalize_season.log -Tail 20
```

O `--check-only` agora informa que 2026 não está mais em andamento; o script
só volta a agir quando uma nova temporada for marcada em `IN_PROGRESS_SEASONS`.

### Nome oficial de Barcelona em 2026

A Jolpica devolve `Barcelona Grand Prix` para a etapa de Catalunya de 2026,
enquanto a [fonte oficial da F1](https://www.formula1.com/en/racing/2026/barcelona-catalunya)
usa `Barcelona-Catalunya Grand Prix` (o nome `Spanish Grand Prix` passou para o
Madring, R14). A correção é gravada no próprio banco na importação e reaplicada
nas reimportações de 2026, então o nome oficial aparece no painel, no CSV do
calendário e no ZIP. A exibição também registra URL e data da conferência, e o
detalhe do GP mostra um link para a página oficial. A substituição só acontece
se a primária trouxer exatamente `Barcelona Grand Prix` na etapa 7; qualquer
outro nome é preservado.

---

## Estrutura do projeto

```
f1-data-center/
├── app.py                 # dashboard Streamlit (só lê o banco local)
├── requirements.txt
├── data/
│   ├── f1.db              # banco SQLite (não versionado)
│   └── validation_report.json
├── docs/
│   ├── PROJETO_F1.md      # documento central do projeto
│   ├── CHANGELOG.md
│   └── app_prototipo_original.py
├── scripts/
│   ├── update_season.py   # atualização agendada + commit/push (CLI)
│   └── seed_wiki_entities.py  # cadastro mínimo de pilotos/equipes da Wikipédia
├── logs/
│   └── update_season.log  # log das atualizações automáticas
├── f1dc/
│   ├── config.py          # temporadas, caminhos, expectativas
│   ├── api.py             # cliente Jolpica (retry, rate limit, paginação)
│   ├── transform.py       # JSON da API -> linhas do banco
│   ├── db.py              # esquema SQLite e upserts idempotentes
│   ├── ingest.py          # importação por temporada (CLI)
│   ├── wikipedia.py       # poles/voltas rápidas complementares (CLI)
│   ├── wikipedia_qualifying.py  # qualifying de 1965–2002 complementar (CLI)
│   ├── validate.py        # checagens de qualidade (CLI)
│   └── data.py            # agregações usadas pelo dashboard
└── tests/                 # pytest
```

---

## Decisões técnicas importantes

1. **Importação por GP, não por temporada.** Os endpoints de temporada paginam
   por linha de resultado, o que pode truncar um GP no meio da página. Buscar
   `/{season}/{round}/results.json` garante o GP inteiro em uma resposta.
2. **Reimportação idempotente.** Cada temporada é apagada e regravada dentro de
   uma transação. Rodar de novo atualiza sem duplicar.
3. **`points` da API já inclui o ponto de volta mais rápida** quando a regra
   valia (2019–2024). Por isso não somamos bônus por conta própria.
4. **Desclassificação tem duas formas na fonte.** Às vezes vem como
   `positionText = "D"`, às vezes só como `status = "Disqualified"` (ex.:
   Russell em Spa 2024). As duas são tratadas para não contar vitória/pódio
   indevido.
5. **Pole ≠ P1 do grid.** A pole vem da classificação; o grid efetivo é exibido
   em coluna separada. Penalidades não são inferidas. Quando a fonte primária
   não tem a pole/volta rápida, a Wikipédia (pt, 1972–2003) ou o infobox do GP
   na Wikipédia (en, voltas rápidas de 1965–1971) preenche a lacuna em tabela
   separada, com URL e data. O qualifying de 1965 a 2002, ausente na primária
   em 1965–1993 e na maior parte dos GPs de 1996–2002, foi complementado pela
   Wikipédia (en) na própria tabela de classificação, com
   `source_url`/`fetched_at` por linha e sem tocar nos GPs da fonte primária.
   Em 1994 a primária cobre 15 de 16 GPs; o GP restante foi complementado e as
   divergências conhecidas ficaram documentadas no código.
6. **Dado ausente ≠ zero.** Campos ausentes ficam `NULL`.

---

## Limitações conhecidas

- Em **1965–1969** a fonte primária não traz qualifying nem premiações em todos
  os GPs: o qualifying veio das tabelas das páginas de GP da Wikipédia (en), e
  as poles foram lidas do P1 dessa classificação. As voltas rápidas de
  1965–1969 vieram do infobox das mesmas páginas (en), com `source_url` e
  `fetched_at`. Em 1965–1968 a regra de descarte de resultados e, em
  1965–1969, a regra do melhor carro por equipe no campeonato de construtores
  exigem os ajustes contábeis documentados em `f1dc/config.py`; a validação
  reconcilia a soma bruta com o standings oficial da Jolpica sem alterar os
  resultados importados.
- Em **1970–1993** a fonte primária não traz nenhuma linha de qualifying; todos
  os GPs de cada ano foram complementados pela Wikipédia (en). Em **1994** a
  primária cobre 15 GPs e o restante foi complementado. Em **1995** o qualifying
  já vem completo da fonte primária. De **1996 a 1999** a primária cobriu 7/16,
  10/17, 7/16 e 3/16 GPs; os demais foram **complementados pela Wikipédia (en)**.
  Em **2000** eram 4 GPs na primária e **13 complementados**; em **2001**, 1 e
  **16**; em **2002**, 2 e **15**. A fonte primária continua tendo prioridade nos
  GPs que já cobria. Há divergências conhecidas documentadas em
  `f1dc/wikipedia_qualifying.py` (1994 R1/R3/R12, 1997 R2/R3/R8/R9, 1998 R3,
  1999 R2 e 2000 R3). Em **2000 R3** (San Marino) há uma
  divergência conhecida: a
  fonte primária repete o tempo de Ralf Schumacher para Barichello (1:25.871),
  enquanto a Wikipédia e a formula1.com registram 1:25.242; o valor da fonte
  primária foi mantido e documentado. Até **2003** a fonte também não traz volta
  mais rápida em todos os GPs; as poles e voltas rápidas ausentes nesse período
  foram complementadas com proveniência (Wikipédia pt em 1972–2003; infobox do
  GP na Wikipédia en para as voltas rápidas de 1965–1971; P1 do qualifying para
  as poles de 1965–1971).
- A API pode não trazer volta mais rápida em todos os GPs; nesses casos o painel
  mostra "Não disponível". A única ausência real documentada fora de 1970–2003 é
  Spa 2021 (corrida encerrada sob safety car após 1 volta).
- Penalidades e decisões dos comissários não são inferidas nem exibidas além do
  que a API informa.
- A evolução de pontos por etapa é calculada dos resultados oficiais; a
  classificação exibida é a oficial dos endpoints de standings.
- A pontuação mudou ao longo do período: **até 2009 o vencedor ganhava 10
  pontos; a partir de 2010, 25 pontos** (com o Top 10 pontuando). A soma de
  pontos do painel é informativa e **não é normalizada entre eras**; para
  comparar pilotos de épocas diferentes, use vitórias, pódios e poles.
  Exceções pontuais, como Abu Dhabi 2014 em dobro, vêm da fonte oficial. A regra
  dos melhores resultados vigorou de **1965 a 1968** e de **1975 a 1990**: em
  **1965**, por exemplo, Hill tem 47 pontos brutos e 40 oficiais, e Stewart 34
  brutos e 33 oficiais; em **1966**, Brabham 45 / 42 e Rindt 24 / 22; em
  **1979**, Scheckter tem 60 pontos brutos e 51 oficiais, e Villeneuve 53 brutos
  e 47 oficiais; em **1980** só os 5 melhores de cada metade contavam (Jones 71
  brutos / 67 oficiais, Reutemann 49 / 42) e em **1990** só os 11 melhores
  (Prost 73 / 71, Piquet 44 / 43). De **1965 a 1969** e de **1970 a 1978** o
  campeonato de construtores só creditava o melhor carro de cada equipe em cada
  GP, com descarte dos piores resultados entre 1966 e 1968. Os pontos brutos
  continuam nos resultados; a validação aplica o ajuste oficial de reconciliação
  sem alterar dado importado.
- A temporada 2026 está encerrada: o painel mostra as 23 etapas e a
  classificação final, com Antonelli (442 pontos) e Mercedes (736 pontos)
  como campeões.
- Temporadas futuras ou etapas ainda não realizadas não são preenchidas por
  suposição.

---

## Fonte

- API: <https://api.jolpi.ca/ergast/f1/>
- Documentação: <https://github.com/jolpica/jolpica-f1>
- Complemento de poles/voltas rápidas (1972–2003):
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_1972>,
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_1975>,
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_1980>,
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_1990>,
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_1995>,
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_2000>,
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_2001>,
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_2002> e
  <https://pt.wikipedia.org/wiki/Campeonato_Mundial_de_F%C3%B3rmula_1_de_2003>
- Complemento da classificação de 1965 a 2002: páginas de GP da Wikipédia em
  inglês (por exemplo, <https://en.wikipedia.org/wiki/1965_South_African_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1967_German_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1969_German_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1970_Spanish_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1975_Brazilian_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1980_Dutch_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1996_French_Grand_Prix>,
  <https://en.wikipedia.org/wiki/2000_Australian_Grand_Prix>,
  <https://en.wikipedia.org/wiki/2001_Australian_Grand_Prix> e
  <https://en.wikipedia.org/wiki/2002_Australian_Grand_Prix>), que citam os
  arquivos da FIA.
- Voltas rápidas de 1965 a 1971: infobox das páginas de GP da Wikipédia em
  inglês (por exemplo, <https://en.wikipedia.org/wiki/1965_United_States_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1967_United_States_Grand_Prix>,
  <https://en.wikipedia.org/wiki/1970_South_African_Grand_Prix> e
  <https://en.wikipedia.org/wiki/1971_South_African_Grand_Prix>). As poles
  desses anos vêm do P1 do qualifying importado.
- Conferência externa: <https://www.formula1.com/> e <https://www.fia.com/>
