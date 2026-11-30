# CTI Insights — Ciência de dados (Python)

Serviço de **ETL e estatística** do CTI Insights. Ele recebe da API Java as linhas da planilha que já foram validadas, **limpa e padroniza** os dados, **calcula as estatísticas** da carteira, **escreve análises em português** e **grava tudo no PostgreSQL**. O dashboard do front mostra exatamente o que este serviço gravou.

> **Origem do código:** este serviço foi fornecido pela orientação do curso e é usado no projeto sem alterações. Este README documenta o que ele faz e como ele se encaixa no restante do sistema.

| | Endereço local |
|---|---|
| Verificação de funcionamento | http://localhost:8000/saude |
| Documentação interativa (Swagger) | http://localhost:8000/docs |
| Especificação (ReDoc) | http://localhost:8000/redoc |

Voltar ao [README geral](../README.md) · [API Java](../backend/cti_insights/README.md) · [Front-end](../FrontEnd/README.md)

---

## Índice

1. [Papel no sistema](#papel-no-sistema)
2. [Tecnologias](#tecnologias)
3. [Arquivos](#arquivos)
4. [O caminho de um lote](#o-caminho-de-um-lote)
5. [Rotas da API](#rotas-da-api)
6. [Limpeza e padronização](#limpeza-e-padronização)
7. [Quando uma linha é recusada](#quando-uma-linha-é-recusada)
8. [Estatísticas calculadas](#estatísticas-calculadas)
9. [Frases de análise](#frases-de-análise)
10. [Gravação no banco](#gravação-no-banco)
11. [Configuração](#configuração)
12. [Como rodar](#como-rodar)
13. [Como testar](#como-testar)
14. [Deploy](#deploy)
15. [Pontos de atenção](#pontos-de-atenção)

---

## Papel no sistema

```
 Front (Vue)             API Java                    Python (este serviço)              PostgreSQL
 ───────────             ────────                    ─────────────────────              ──────────
 valida e envia  ──►  valida de novo  ──►  POST /etl  ──►  cria o lote
 as linhas boas       e encaminha                          limpa → calcula → grava ───►  upload_lote
                                                                                         cliente · contrato
                                                                                         consultor · segmento · servico
 mostra gráficos ◄── GET /dashboard ◄──────────────────────────────────────────────────  estatistica_lote
```

O Python **é quem cria o lote e grava todos os dados analíticos**. A API Java só grava usuários; para o dashboard, ela apenas lê do banco o resultado que o Python deixou. O Python também **não devolve estatísticas** na resposta: ele grava no banco e responde só `{"ok": true}`.

---

## Tecnologias

| Pacote (`requirements.txt`) | Uso no projeto |
|---|---|
| pandas ≥ 2.2 | Guarda a planilha como tabela (`DataFrame`) e faz limpeza, agrupamentos e medidas |
| NumPy ≥ 1.26 | Base numérica do pandas e do SciPy |
| SciPy ≥ 1.13 | Correlação de Pearson e de Spearman (`scipy.stats`) |
| FastAPI ≥ 0.115 | Cria as rotas `/saude`, `/etl` e `/testar` e gera o Swagger |
| Uvicorn ≥ 0.30 | Servidor que mantém a API no ar |
| SQLAlchemy ≥ 2.0 | Conexão com o banco, transações e SQL com parâmetros |
| psycopg (binary) ≥ 3.2 | Driver do PostgreSQL usado pelo SQLAlchemy |
| python-dotenv ≥ 1.0 | Lê as variáveis do arquivo `.env` |

O código usa a sintaxe `X | None`, então exige **Python 3.10 ou superior**. O Pydantic vem junto com o FastAPI e valida o corpo do `POST /etl`.

---

## Arquivos

```
analytics-python/
├── api.py               # rotas HTTP, conferência da chave e formato do pedido
├── main.py              # processar_lote(): cria o lote → limpa → calcula → grava
├── limpeza.py           # transformação: limpa, padroniza, converte tipos, recusa linhas
├── analise.py           # estatísticas e agrupamentos (monta o JSON do dashboard)
├── insights.py          # frases de análise em português
├── banco.py             # único arquivo que acessa o banco
├── config.py            # lê o .env e monta a URL de conexão
├── testar_conexao.py    # confere se o .env dá acesso ao banco
├── amostras/
│   └── clientes.json    # 2 clientes de exemplo para o POST /testar
├── requirements.txt
└── .env.example         # modelo das variáveis de ambiente
```

---

## O caminho de um lote

1. O Java chama `POST /etl` com as linhas **válidas** e as contagens da planilha.
2. A API confere a chave `X-ETL-Key` e se há ao menos uma linha.
3. `processar_lote()` **cria o lote** em `upload_lote` com status `PROCESSANDO` e recebe o id.
4. `tratar()` (em `limpeza.py`) limpa e padroniza; linhas que ainda tiverem problema são recusadas.
5. `calcular()` (em `analise.py`) gera o JSON de estatísticas e as frases.
6. `gravar_resultado()` (em `banco.py`) grava clientes, contratos e o JSON **numa única transação**, e muda o lote para `PROCESSADO`.
7. Se qualquer passo depois da criação do lote falhar, o lote vira `ERRO` com o motivo (até 480 caracteres), que o front mostra no dashboard, e a API responde `500`.

| Status do lote | Quando |
|---|---|
| `PROCESSANDO` | Lote criado, ETL em andamento |
| `PROCESSADO` | Dados e estatísticas gravados |
| `ERRO` | Falha em alguma etapa; o motivo fica em `mensagem` |

Como a gravação final é uma transação só, o resultado é "tudo ou nada": se algo falhar no meio, nenhum cliente daquele lote fica gravado pela metade.

---

## Rotas da API

| Método | Rota | Quem chama | Função |
|---|---|---|---|
| `GET` | `/saude` | monitoramento, deploy | Responde `{"status":"ok"}` |
| `POST` | `/etl` | **somente a API Java** | Cria o lote, processa e grava |
| `POST` | `/testar` | desenvolvedor (Swagger) | Limpa e calcula uma lista de clientes, **sem gravar nada** |

### `POST /etl`

**Cabeçalho:** `X-ETL-Key`, com o mesmo valor da variável `ETL_API_KEY`. Se `ETL_API_KEY` estiver vazia, a chave não é exigida (só para estudo local).

**Corpo** (classe `Pedido`):

| Campo | Tipo | Padrão | Descrição |
|---|---|---|---|
| `arquivoNome` | texto | `"planilha"` | Nome do arquivo enviado |
| `recebidas` | inteiro | obrigatório | Total de linhas da planilha, boas e ruins |
| `invalidas` | inteiro | `0` | Quantas linhas tinham erro e **não** foram enviadas |
| `comAviso` | inteiro | `0` | Quantas linhas válidas tinham aviso |
| `linhas` | lista de objetos | obrigatório | Só as linhas válidas |

```json
{
  "arquivoNome": "dados.xlsx",
  "recebidas": 38,
  "invalidas": 6,
  "comAviso": 3,
  "linhas": [
    { "codigoCliente": "CTI001", "nomeCliente": "Metalúrgica Horizonte", "consultor": "Ana Souza",
      "segmento": "IND.", "nivelCliente": "A", "faturamentoAnual": 1850000,
      "servicosContratados": "Internet Dedicada;Firewall", "dataContratacao": "2025-01-15",
      "cidade": "Campinas", "uf": "SP" }
  ]
}
```

Os nomes das colunas podem vir em `camelCase` ou `snake_case`: a limpeza converte tudo para `snake_case`.

**Respostas:**

| Código | Situação |
|---|---|
| `200` | `{"ok": true}`: lote processado e gravado |
| `401` | `X-ETL-Key` ausente ou diferente de `ETL_API_KEY` |
| `422` | Lista de linhas vazia, ou corpo fora do formato esperado |
| `500` | Falha no ETL; o `detail` traz o motivo e o lote fica com status `ERRO` |

### `POST /testar`

Recebe só a **lista** de clientes (o mesmo formato de `amostras/clientes.json`), roda `tratar()` e `calcular()` e devolve o JSON completo de estatísticas. Não abre conexão com o banco.

---

## Limpeza e padronização

A função `tratar()` (em `limpeza.py`) recebe a tabela bruta e devolve a tabela tratada, as linhas recusadas com os motivos, quantas correções foram feitas e quais segmentos foram corrigidos.

| Etapa | O que faz |
|---|---|
| Nomes das colunas | `codigoCliente` → `codigo_cliente`; colunas ausentes são criadas vazias |
| Limpeza de texto | Remove espaços das pontas e repetidos; vazio, `NaN` ou só espaços viram `None` |
| Padronização | Código e nível em maiúsculas; consultor em nome próprio; segmento e serviços pelos dicionários; UF em maiúsculas |
| Conversão de tipos | Faturamento vira número; data vira data |
| Validação de proteção | Anota os motivos de recusa de cada linha |
| Separação | Linha sem motivo vai para a tabela tratada; linha com motivo vai para as recusadas |

**Textos**

| Antes | Depois |
|---|---|
| `"  ana   souza "` | `"ana souza"` (e depois `"Ana Souza"`) |
| `"cti001"` | `"CTI001"` |
| `"b"` | `"B"` |
| `"sp"` | `"SP"` |
| UF com mais de 2 letras ou com número | `None` (a linha **não** é recusada: UF é opcional) |

**Nomes próprios.** Cada palavra do consultor recebe inicial maiúscula, exceto as partículas `de`, `da`, `do`, `das`, `dos` e `e` fora do início: `MARIA DA SILVA` → `Maria da Silva`.

**Segmento.** O texto é simplificado (minúsculas, sem acento, símbolos viram espaço) e procurado no dicionário:

| Escrito na planilha | Segmento oficial |
|---|---|
| `ind`, `IND.`, `industria`, `industrial` | Indústria |
| `com`, `comercio` | Comércio |
| `serv`, `servico`, `servicos` | Serviços |
| `saude` | Saúde |
| `edu`, `educacao` | Educação |
| `tec`, `ti`, `tecnologia` | Tecnologia |

**Serviços.** A lista é separada por `;`, cada item é limpo, procurado no dicionário (Internet Dedicada, Link Empresarial, Firewall, Backup, MPLS e Cloud) e as repetições são removidas. Um serviço fora do dicionário **é aceito**, apenas com as iniciais maiúsculas. Cada serviço vira um contrato no banco.

| Antes | Depois |
|---|---|
| `"backup; Firewall;;BACKUP; mpls"` | `["Backup", "Firewall", "MPLS"]` |
| `"suporte remoto"` | `["Suporte Remoto"]` |

**Faturamento.** Remove `R$` e espaços e decide qual símbolo é o decimal:

| Antes | Depois | Regra |
|---|---|---|
| `1850000` | `1850000.0` | Já é número |
| `"R$ 1.850.000,50"` | `1850000.5` | Ponto e vírgula juntos: o **último** símbolo é o decimal |
| `"1,850,000.50"` | `1850000.5` | Idem, formato americano |
| `"1850,50"` | `1850.5` | Uma vírgula só: decimal |
| `"940.000"` | `940000.0` | Só pontos em grupos de 3 dígitos: milhar |
| `"abc"` | `None` | Contém caractere que não é número |

**Datas.** Aceita `aaaa-mm-dd` (inclusive com hora depois), `dd/mm/aaaa` e datas já convertidas pelo Excel. Data inexistente (como `31/02/2025`) vira `None`. Cada data também gera o mês no formato `aaaa-mm`, usado na série mensal.

---

## Quando uma linha é recusada

Uma linha **não vai para o banco** se tiver qualquer um destes problemas (todos os motivos da linha são anotados juntos):

| Regra | Motivo registrado |
|---|---|
| Algum dos 8 campos obrigatórios vazio ou que não pôde ser convertido: `codigo_cliente`, `nome_cliente`, `consultor`, `segmento`, `nivel_cliente`, `faturamento_anual`, `servicos_contratados`, `data_contratacao` | `<campo>: vazio ou inválido` |
| Segmento fora do dicionário | `segmento: 'Agro' não reconhecido` |
| Nível diferente de A, B ou C | `nivel_cliente: 'D' fora de A/B/C` |
| Faturamento negativo | `faturamento_anual: negativo` |
| Código repetido (vale a primeira ocorrência) | `codigo_cliente: duplicado` |

`cidade` e `uf` são opcionais. Como o front e a API Java aplicam regras equivalentes antes do envio, no fluxo normal nenhuma linha chega aqui para ser recusada: esta etapa é a **última proteção**. Se houver recusas, a quantidade aparece na mensagem do lote.

---

## Estatísticas calculadas

A função `calcular()` (em `analise.py`) devolve um dicionário que é gravado como JSON em `estatistica_lote.resultado`. Se não restar nenhum cliente válido, ela lança um erro e o lote vira `ERRO`.

| Bloco do JSON | Conteúdo |
|---|---|
| `geradoEm` | Data e hora da geração (UTC) |
| `resumo` | Total de clientes, faturamento total, **média**, **mediana**, **desvio padrão** (amostral, divide por *n − 1*), mínimo, máximo, **quartis** Q1 e Q3, **coeficiente de variação**, média de serviços por cliente, número de consultores e as **modas**: segmento, nível e serviço mais frequentes |
| `porSegmento`, `porNivel`, `porConsultor` | Para cada grupo: clientes, % de clientes, faturamento total, % do faturamento, média, mediana, desvio padrão, mínimo e máximo. Ordenados do grupo com mais clientes para o menor (o nível sai de A a C) |
| `porServico` | Clientes que contrataram cada serviço, % da base e faturamento médio |
| `porMes` | Contratações, faturamento e total acumulado por mês, **incluindo os meses sem nenhuma contratação** |
| `correlacao` | Correlação de **Pearson** e de **Spearman** entre a quantidade de serviços e o faturamento, com p-valor e uma frase de interpretação (forte a partir de 0,7; moderada a partir de 0,4; fraca abaixo disso) |
| `topClientes` | Os 5 clientes de maior faturamento |
| `qualidade` | Linhas recebidas, válidas e inválidas, quantas correções de segmento, consultor e nível foram feitas, e quais grafias de segmento foram corrigidas |
| `insights` | Frases de análise (próxima seção) |

Com um cliente só, o desvio padrão e o coeficiente de variação ficam `null`. A correlação só é calculada com pelo menos 3 clientes e com variação nos dois lados; senão fica `null`. Valores `NaN` ou infinitos viram `null`, porque JSON não os aceita.

> O dashboard do front usa `resumo`, `porSegmento`, `porNivel`, `porConsultor`, `porMes`, `topClientes`, `qualidade.linhasInvalidas` e `insights`. Os demais blocos já estão gravados e podem ganhar tela sem mudar o Python.

### Exemplo real (`amostras/clientes.json`, 2 clientes)

| Indicador | Resultado |
|---|---|
| Faturamento total | R$ 2.270.000,00 |
| Média e mediana | R$ 1.135.000,00 |
| Desvio padrão | R$ 1.011.162,70 |
| Q1 / Q3 | R$ 777.500,00 / R$ 1.492.500,00 |
| Segmentos | `IND.` → Indústria, `Comercio` → Comércio |
| Consultor | `carlos lima` → Carlos Lima |
| Correlação | `null` (poucos dados) |

---

## Frases de análise

`gerar_insights()` (em `insights.py`) transforma os números em frases, com valores em reais (`R$ 1.135.000,00`) e percentuais com vírgula. Até 7 frases são geradas:

1. O segmento com mais clientes.
2. Média contra mediana: se a média passa da mediana em mais de 10%, avisa que poucos clientes grandes puxam a média; senão, diz que a carteira é equilibrada.
3. Quanto do faturamento vem do nível A e quanto ele pesa em clientes.
4. O consultor com maior faturamento sob gestão.
5. O serviço mais contratado.
6. O mês de pico de contratações (ou, se o pico se repete em muitos meses, que as contratações ficaram distribuídas).
7. A correlação entre serviços e faturamento, quando foi possível calcular.

---

## Gravação no banco

`banco.py` é o único arquivo que acessa o banco, sempre com SQL parametrizado (`:parametros`), o que evita SQL injection.

| Função | O que faz |
|---|---|
| `criar_engine()` | Abre o pool de conexões; `pool_pre_ping` testa a conexão antes de usar (útil quando o banco "dorme") |
| `criar_lote()` | Insere o lote em `upload_lote` com status `PROCESSANDO` e devolve o id |
| `marcar_erro()` | Muda o lote para `ERRO` e grava o motivo |
| `gravar_resultado()` | Grava clientes, contratos e estatísticas e muda o lote para `PROCESSADO`, tudo em **uma transação** |

Dentro de `gravar_resultado()`:

1. Para cada cliente, busca ou cria o **consultor** e o **segmento** (`INSERT ... ON CONFLICT (nome) DO NOTHING`) e grava o **cliente**.
2. Para cada serviço do cliente, busca ou cria o **serviço** e grava um **contrato** com a data de contratação.
3. Grava o JSON completo em `estatistica_lote`.
4. Atualiza o lote para `PROCESSADO` com a mensagem `ETL concluído: N clientes tratados.`.

Os textos são cortados no tamanho das colunas (código 60, nome 255, consultor 120, segmento 40, serviço 120, cidade 120). Datas e horas são gravadas em UTC sem fuso, igual à API Java. As **tabelas são criadas pela API Java** (`schema.sql`) quando ela sobe; o Python não cria estrutura.

---

## Configuração

Copie `.env.example` para `.env` (o `.env` não vai para o Git) e preencha:

| Variável | Padrão se vazia | Descrição |
|---|---|---|
| `DB_HOST` | `localhost` | Servidor do banco |
| `DB_PORT` | `5432` | Porta |
| `DB_NAME` | `ctiinsights` | Nome do banco (o mesmo da API Java) |
| `DB_USER` / `DB_PASSWORD` | `cti` / `cti123` | Credenciais |
| `DB_SSLMODE` | `prefer` | Use `require` em Azure ou Neon |
| `ETL_API_KEY` | vazio (sem chave) | Chave exigida em `X-ETL-Key`; deve ser igual a `ETL_KEY` da API Java |

`config.py` monta a URL `postgresql+psycopg://...` com `URL.create` do SQLAlchemy, que escapa caracteres especiais da senha.

---

## Como rodar

```bash
cd analytics-python
python -m venv .venv
.venv\Scripts\activate                 # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
copy .env.example .env                 # Linux/macOS: cp .env.example .env
uvicorn api:app --port 8000            # acrescente --reload durante o desenvolvimento
```

Na API Java, `ETL_URL` deve apontar para `http://localhost:8000/etl`. Ordem para rodar tudo: Python → API Java → front.

---

## Como testar

| # | Teste | Como | Precisa de |
|---|---|---|---|
| 1 | Conexão com o banco | `python testar_conexao.py` | `.env` preenchido |
| 2 | Limpeza e cálculo, sem gravar | Swagger → `POST /testar` com o conteúdo de `amostras/clientes.json` | serviço no ar |
| 3 | Fluxo completo | Enviar uma planilha pela tela **Upload** do front | os três serviços e o banco |

**1.** `testar_conexao.py` mostra a versão do PostgreSQL e quantos lotes existem. Se as tabelas ainda não existirem, avisa para rodar a API Java uma vez.

**2.** Pelo terminal:

```bash
curl -X POST http://localhost:8000/testar -H "Content-Type: application/json" -d @amostras/clientes.json
```

Esperado: média e mediana de R$ 1.135.000,00, segmentos padronizados para Indústria e Comércio e consultor `Carlos Lima`.

**3.** Depois do envio, o lote aparece como `PROCESSADO` e o dashboard mostra os números gravados.

---

## Deploy

Rode o comando abaixo dentro da pasta `analytics-python/`:

```
uvicorn api:app --host 0.0.0.0 --port $PORT
```

Cadastre no serviço de hospedagem as variáveis `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_SSLMODE=require` e `ETL_API_KEY`. Depois, confira `/saude` e `/docs`. Na API Java, `ETL_URL` deve apontar para o endereço público terminado em `/etl` e `ETL_KEY` deve ter o mesmo valor de `ETL_API_KEY`.

---

## Pontos de atenção

- **`/saude` e `/testar` não pedem a chave.** Só o `/etl` confere `X-ETL-Key`. O `/testar` não grava nada, mas fica aberto para quem souber o endereço; em produção, vale restringir ou desligar essa rota.
- **Sem `ETL_API_KEY`, o `/etl` fica aberto.** Isso é aceitável só no computador de estudo.
- **Cada chamada ao `/etl` cria um lote novo.** Se a API Java repetir a chamada, o mesmo conteúdo é gravado de novo em outro lote.
- **Segmento fora da lista recusa a linha.** O front aceita `Outros`, mas nem a API Java nem o Python reconhecem esse segmento; a linha seria barrada antes de chegar aqui.
- **Estatísticas gravadas, ainda sem tela:** `porServico`, `correlacao` e várias medidas do `resumo` (desvio padrão, quartis, coeficiente de variação).