# CTI Insights — Front-end (Vue 3)

Interface web do **CTI Insights**. A pessoa envia uma planilha de clientes, vê no próprio navegador o que está errado em cada linha, libera só as linhas corretas para o servidor e acompanha os indicadores num dashboard. Contas novas só entram depois de aprovadas por um administrador.

| | Endereço |
|---|---|
| Aplicação publicada (Vercel) | https://cti-insights-individual-b1ut.vercel.app/ |
| Local | http://localhost:5173 |
| API consumida | definida em `VITE_API_URL` (termina em `/api`) |

Voltar ao [README geral do projeto](../README.md) · Documentação da [API Java](../backend/cti_insights/README.md)

---

## Índice

1. [Tecnologias](#tecnologias)
2. [O que o front faz](#o-que-o-front-faz)
3. [Telas e rotas](#telas-e-rotas)
4. [Acesso: cadastro, aprovação e perfis](#acesso-cadastro-aprovação-e-perfis)
5. [Fluxo da planilha](#fluxo-da-planilha)
6. [Regras de validação no navegador](#regras-de-validação-no-navegador)
7. [Organização do código](#organização-do-código)
8. [Estado global (Pinia)](#estado-global-pinia)
9. [Comunicação com a API (Axios)](#comunicação-com-a-api-axios)
10. [Dashboard](#dashboard)
11. [Configuração e execução](#configuração-e-execução)
12. [Deploy na Vercel](#deploy-na-vercel)
13. [Pontos de atenção](#pontos-de-atenção)

---

## Tecnologias

| Pacote | Versão (`package.json`) | Papel no projeto |
|---|---|---|
| Vue | ^3.5 | Interface, com `<script setup>` (Composition API) |
| Vite | ^8.2 | Servidor de desenvolvimento e build |
| Pinia | ^4.0 | Estado global: sessão (`auth`) e planilha (`upload`) |
| Vue Router | ^4.6 | Rotas e proteção de telas |
| Axios | ^1.20 | Chamadas HTTP, com token enviado automaticamente |
| Tailwind CSS | ^4.3 (`@tailwindcss/vite`) | Estilo; as classes são usadas direto nos templates |
| SheetJS (`xlsx`) | ^0.18 | Leitura de `.xlsx`, `.xls` e `.csv` no navegador |
| lucide-vue-next | ^1.0 | Biblioteca de ícones instalada; as telas atuais usam ícones SVG escritos à mão |

O alias `@` aponta para `src/` (configurado no `vite.config.js`).

---

## O que o front faz

| Função | Onde | Chamada à API |
|---|---|---|
| Página inicial pública | `home.vue` | nenhuma |
| Pedir acesso (cadastro) | `cadastro.vue` | `POST /auth/register` |
| Entrar | `login.vue` | `POST /auth/login` |
| Ler e validar a planilha | `upload.vue`, `uploadStore.js` | nenhuma: acontece no navegador |
| Enviar as linhas válidas | `upload.vue` | `POST /uploads/validadas` |
| Relatório da validação | `relatorios.vue` | nenhuma: usa os dados já lidos |
| Dashboard | `dashboard.vue` | `GET /dashboard` |
| Aprovar ou bloquear usuários (ADMIN) | `usuarios.vue` | `GET /admin/usuarios`, `PATCH /admin/usuarios/{id}/status` |

O navegador **só conversa com a API Java**. Banco de dados e serviço em Python nunca são acessados diretamente pelo front.

---

## Telas e rotas

| Tela | Rota | Quem acessa | O que mostra |
|---|---|---|---|
| Home | `/` | todos | Apresentação do sistema, funcionalidades e "como funciona" |
| Login | `/login` | todos | E-mail e senha; exibe o motivo quando a API recusa (conta pendente, bloqueada, senha errada) |
| Cadastro | `/cadastro` | todos | Pedido de acesso; avisa que é preciso aguardar a aprovação |
| Upload | `/upload` | logado | Seleção ou arraste do arquivo, resumo da leitura e botão de envio |
| Relatórios | `/relatorios` | logado | Detalhe de tudo o que foi encontrado na planilha |
| Dashboard | `/dashboard` | logado | Indicadores e gráficos do último lote processado |
| Usuários | `/usuario` | **ADMIN** | Tabela de contas com botões Aprovar e Bloquear |

Qualquer endereço que não exista redireciona para `/`.

**Guarda de rotas** (`router/index.js`): antes de cada navegação, o roteador lê `token` e `perfil` no `localStorage`.

- Rota privada sem token → vai para `/login`.
- Rota de administrador com perfil diferente de `ADMIN` → vai para `/dashboard`.

Essa guarda só esconde as telas. Quem realmente recusa um pedido sem token válido ou sem permissão é a API (`401` e `403`).

**Menu lateral** (`sidebar.vue`): Dashboard, Usuários (só aparece para ADMIN), Relatórios e Upload. Pode ser recolhido no desktop e vira uma gaveta com botão de menu no celular.

---

## Acesso: cadastro, aprovação e perfis

1. Na tela **Cadastro** a pessoa informa nome, e-mail e senha. A conta nasce **pendente**: ela ainda não consegue entrar.
2. Um **ADMIN** abre **Usuários** (`/usuario`), vê a lista e clica em **Aprovar** ou **Bloquear**. A tabela mostra o status de cada conta (aprovado em verde, bloqueado em vermelho, pendente em amarelo).
3. Com a conta aprovada, o **Login** funciona: a API devolve `{ token, usuario: { nome, perfil } }`.
4. O front guarda `token`, `perfil` e `nome` no `localStorage`, o que mantém a sessão ao recarregar a página.
5. O **Sair** limpa esses três valores e volta para `/login`.

Se o token vencer ou a conta for bloqueada enquanto a pessoa usa o sistema, a API responde `401`. O interceptor do Axios limpa o `localStorage` e leva para `/login` (detalhes em [Comunicação com a API](#comunicação-com-a-api-axios)).

---

## Fluxo da planilha

```
 Escolher arquivo ──► Ler (SheetJS) ──► Limpar e validar ──► Relatório ──► Enviar válidas ──► Dashboard
   (upload.vue)        (uploadStore)      (uploadStore)    (relatorios.vue)  POST /uploads/validadas  GET /dashboard
```

1. **Escolha do arquivo.** Arrastar para a área de upload ou clicar em selecionar. Aceita `.xlsx`, `.xls` e `.csv` de até **10 MB**; qualquer outra coisa gera uma mensagem de erro.
2. **Leitura.** O SheetJS lê a **primeira aba**. No CSV, tudo é lido como texto para que `1500,50` não seja interpretado errado.
3. **Limpeza.** Os nomes das colunas são normalizados (sem acento, minúsculas, `_` no lugar de espaço) e os espaços sobrando nos textos são removidos. Cada linha guarda o **número real que ela tem no Excel**, mesmo quando há linhas em branco no meio.
4. **Colunas obrigatórias.** Se faltar alguma, a leitura para e a tela lista quais colunas não foram encontradas.
5. **Validação linha a linha.** Cada linha recebe uma lista de erros (impedem o envio) e de avisos (correções automáticas feitas).
6. **Resumo na tela de Upload.** Linhas carregadas, colunas encontradas, registros válidos e registros com erro, com a porcentagem de cada um.
7. **Relatório.** Informações do processamento, quantidade de erros por tipo e uma tabela com **linha, código, cliente, campo, tipo e descrição** de cada problema, para a pessoa saber exatamente o que corrigir na planilha.
8. **Envio.** O botão **Enviar dados validados** manda **somente as linhas sem erro**. Elas seguem no formato esperado pela API (faturamento como `"1850000.00"`, data como `aaaa-mm-dd`), junto com o nome do arquivo e a quantidade de linhas descartadas. Linhas com erro nunca saem do navegador.
9. **Resposta.** A tela mostra quantas linhas foram gravadas e lista as que o servidor ainda rejeitou, se houver. Depois do envio, o botão "Ver dashboard" leva aos gráficos.

Se a planilha tiver uma coluna de e-mail (`email`, `e-mail`, `email_cliente`...), ela também é validada; sem a coluna, essa validação não acontece.

---

## Regras de validação no navegador

As regras ficam em `src/stores/uploadStore.js`.

**Colunas que a planilha precisa ter:** `codigo_cliente`, `nome_cliente`, `consultor`, `segmento`, `nivel_cliente`, `faturamento_anual`, `servicos_contratados`, `data_contratacao`, `cidade`, `uf`.

| Tipo | Campo | Regra |
|---|---|---|
| Campo vazio | todos | Os dez campos acima são obrigatórios em cada linha |
| Duplicado | `codigo_cliente` | Todas as linhas com o mesmo código são marcadas, e a mensagem diz em quais outras linhas ele aparece |
| Fora do padrão | `codigo_cliente` | Formato `CTI001`, `CTI002`... (minúsculas são aceitas e viram maiúsculas) |
| Fora do padrão | `segmento` | Indústria, Comércio, Serviços, Saúde, Educação, Tecnologia ou Outros; aceita variações como `IND.` ou `industria` |
| Fora do padrão | `nivel_cliente` | A, B ou C (minúscula é corrigida) |
| Fora do padrão | `faturamento_anual` | Número não negativo; aceita `1500`, `1500,50` e `R$ 1.500,00` |
| Fora do padrão | `data_contratacao` | Data real em `dd/mm/aaaa`, `aaaa-mm-dd` ou número de data do Excel; não pode ser futura nem anterior a 1900 |
| Fora do padrão | `uf` | Sigla de um dos 27 estados |
| E-mail inválido | coluna de e-mail | Formato `nome@dominio.com`, quando a coluna existe |

**Correções automáticas (avisos).** Não bloqueiam o envio, mas são contadas: espaços removidos e textos padronizados (por exemplo, `ind.` → `Indústria`, `a` → `A`, `1500` → `R$ 1.500,00`).

> Por que validar aqui se o servidor valida de novo? O front existe para **a pessoa**: mostra todos os problemas de uma vez, na linha certa, sem esperar a rede. O servidor existe para **o sistema**: ele não confia no que vem do navegador e refaz as regras. Ver a seção de validação no README da API.

---

## Organização do código

```
FrontEnd/
├── index.html
├── vite.config.js               # plugins Vue e Tailwind; alias "@" para src/
├── package.json
├── .env.example                 # modelo da variável VITE_API_URL
├── public/
│   └── favicon.svg
└── src/
    ├── main.js                  # cria o app e registra Pinia e Router
    ├── App.vue                  # só renderiza <RouterView>
    ├── style.css                # importa o Tailwind
    ├── router/
    │   └── index.js             # rotas e guarda de navegação
    ├── stores/
    │   ├── auth.js              # sessão: token, perfil e nome
    │   └── uploadStore.js       # leitura, validação e envio da planilha
    ├── Service/
    │   └── api.js               # Axios, interceptors e funções de cada endpoint
    ├── components/
    │   └── sidebar.vue          # menu lateral e botão Sair
    └── views/
        ├── home.vue
        ├── login.vue
        ├── cadastro.vue
        ├── upload.vue
        ├── relatorios.vue
        ├── dashboard.vue
        └── usuarios.vue
```

### Caminho dos dados

```
 views/*.vue ──► stores/ (Pinia) ──► Service/api.js ──► API Spring Boot
   telas          estado e regras      única porta de saída   (Authorization: Bearer token)
```

- As **views** mostram dados e reagem a cliques.
- As **stores** guardam o que várias telas precisam compartilhar (a planilha lida aparece no Upload e no Relatório sem ser lida de novo).
- O **`api.js`** é o único arquivo que conhece a URL da API e o token. As telas que só listam dados (`dashboard.vue` e `usuarios.vue`) chamam os serviços de lá diretamente, porque esse estado não é compartilhado.

---

## Estado global (Pinia)

### `stores/auth.js` — sessão

| Tipo | Nome | Descrição |
|---|---|---|
| State | `token`, `perfil`, `nome` | Iniciados a partir do `localStorage` |
| Getters | `estaLogado` | `true` quando existe token |
| | `ehAdmin` | `true` quando o perfil é `ADMIN` (controla o item "Usuários" do menu) |
| Actions | `login(email, senha)` | Chama `POST /auth/login` e grava token, perfil e nome |
| | `logout()` | Zera o estado e limpa o `localStorage` |

### `stores/uploadStore.js` — planilha

| Tipo | Nome | Descrição |
|---|---|---|
| State | `arquivo`, `dataUpload` | Arquivo escolhido e horário do upload |
| | `dadosOriginais`, `dadosTratados` | Linhas brutas e linhas depois da limpeza e validação |
| | `erro`, `possuiColunaEmail` | Falha global de leitura; indica se há coluna de e-mail |
| | `enviando`, `erroEnvio`, `resultadoEnvio` | Situação e resposta do envio ao servidor |
| Getters | `totalLinhas`, `totalColunas` | Tamanho da planilha |
| | `totalValidas`, `totalComErro`, `percentualValidas` | Números do resumo |
| | `linhasValidas`, `linhasComErro` | As listas em si (`linhasValidas` é o que vai para o servidor) |
| | `resumoPorTipo`, `errosDetalhados` | Contagem por tipo de erro e lista usada na tabela do relatório |
| | `resumoAvisos`, `avisosDetalhados` | Mesma ideia para as correções automáticas |
| Actions | `lerArquivo(file)` | Confere extensão e tamanho, lê a planilha e chama `tratarDados()` |
| | `tratarDados()` | Limpa, confere colunas obrigatórias e valida cada linha |
| | `enviar()` | Monta o corpo e chama `POST /uploads/validadas` |
| | `limpar()` | Reinicia para uma nova planilha |

---

## Comunicação com a API (Axios)

Todo o contato com o back-end está em `src/Service/api.js`.

- **Endereço:** vem de `VITE_API_URL`; se a variável não existir, usa `http://localhost:8080/api`. Barras no final são removidas.
- **Tempo limite:** 60 segundos por requisição, porque o envio da planilha passa pelo serviço em Python e pode demorar.
- **Interceptor de requisição:** lê o token do `localStorage` e adiciona `Authorization: Bearer <token>` em toda chamada.
- **Interceptor de resposta:** se a API responder `401` numa rota que não seja login ou cadastro, o token venceu. Ele apaga `token`, `perfil` e `nome` e leva para `/login`. Nas rotas de login e cadastro o `401` significa só "senha errada" e não derruba nada.
- **`mensagemDeErro(erro)`:** transforma qualquer falha em uma frase para a tela. Usa os motivos por campo (`campos`) quando existem, senão o texto de `erro` enviado pela API; sem resposta do servidor, avisa que não conseguiu falar com ele.

| Serviço | Função | Requisição |
|---|---|---|
| `authService` | `entrar(email, senha)` | `POST /auth/login` |
| | `cadastrar(dados)` | `POST /auth/register` |
| | `eu()` | `GET /auth/me` |
| `adminService` | `listar(status)` | `GET /admin/usuarios` |
| | `alterarStatus(id, status)` | `PATCH /admin/usuarios/{id}/status` |
| `uploadService` | `enviarValidadas(dados)` | `POST /uploads/validadas` |
| `dashboardService` | `obter(loteId)` | `GET /dashboard` |
| | `lotes()` | `GET /dashboard/lotes` (função pronta, ainda sem tela) |

---

## Dashboard

A tela chama `GET /dashboard` ao abrir. **Nada é calculado no front** além de formatar: os números vêm do JSON que o Python gravou e que a API repassa em `{ lote, estatisticas }`.

| Bloco | Campo do JSON |
|---|---|
| Cabeçalho: nome do arquivo, data do envio e status do lote | `lote` |
| 4 cartões: clientes (e linhas descartadas), faturamento total (e média), consultores, clientes nível A (e % da base) | `resumo`, `porNivel`, `porConsultor`, `qualidade` |
| Contratações por mês (gráfico de linha) | `porMes` |
| Distribuição por nível (rosca) | `porNivel` |
| Clientes por segmento (barras) | `porSegmento` |
| Faturamento por consultor (barras) | `porConsultor` |
| Resumo por segmento (tabela: clientes, % da base, faturamento médio, mediana) | `porSegmento` |
| Maiores clientes | `topClientes` |
| Insights (frases geradas pelo Python) | `insights` |

Os gráficos são desenhados com **SVG e barras em CSS**, sem biblioteca de gráficos.

**Situações da tela:**

- Sem nenhum lote enviado, a API responde `404` e a tela mostra o aviso com um link para o Upload.
- Lote em `PROCESSANDO`: a tela consulta de novo a cada **5 segundos** até o Python terminar, e para sozinha de consultar ao sair da página.
- Lote em `ERRO`: mostra o motivo registrado.

---

## Configuração e execução

**Pré-requisito:** Node.js 20.19 ou superior (exigência do Vite 8) e a [API](../backend/cti_insights/README.md) rodando.

```bash
cd FrontEnd
npm install
cp .env.example .env      # Windows: copy .env.example .env
npm run dev               # http://localhost:5173
```

| Variável | Exemplo | Observação |
|---|---|---|
| `VITE_API_URL` | `http://localhost:8080/api` | Endereço da API terminando em `/api` |

Variáveis `VITE_` são embutidas na hora do build; ao mudar o `.env`, reinicie o `npm run dev`. A origem do front (`http://localhost:5173` no desenvolvimento) precisa estar em `CORS_ORIGINS` na API.

| Comando | O que faz |
|---|---|
| `npm run dev` | Servidor de desenvolvimento com recarga automática |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve o `dist/` localmente para conferência |

Ordem para rodar tudo: serviço Python → API Java → front.

---

## Deploy na Vercel

Aplicação publicada em https://cti-insights-individual-b1ut.vercel.app/.

1. Importar o repositório na Vercel com **Root Directory** `FrontEnd` e framework **Vite** (build `npm run build`, saída `dist`).
2. Em *Environment Variables*, cadastrar `VITE_API_URL` com o endereço público da API terminando em `/api`.
3. Na API, incluir `https://cti-insights-individual-b1ut.vercel.app` em `CORS_ORIGINS` (sem `/` no final); sem isso o navegador bloqueia as chamadas.
4. Como o front é uma SPA, a Vercel precisa devolver o `index.html` para qualquer caminho. Sem isso, atualizar a página em `/dashboard` ou abrir esse link direto resulta em `404`. Isso se resolve com um arquivo `FrontEnd/vercel.json` contendo `{ "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }] }`.

---

## Pontos de atenção

- **Validação do front é mais rígida que a do servidor em alguns casos.** O front exige código no formato `CTI###`, cidade e UF preenchidas, e trata data futura como erro. Já a API aceita outros formatos de código, considera cidade e UF opcionais e trata data futura como aviso. Na direção contrária, o front aceita o segmento `Outros`, que a API ainda não reconhece e rejeitaria no envio.
- **Sessão no `localStorage`.** É a solução simples, que mantém o login ao recarregar a página. A desvantagem é que um ataque de XSS conseguiria ler o token; um sistema real usaria cookie `HttpOnly`.
- **A guarda de rotas é só visual.** Quem protege os dados é a API.
- **Relatório depende da planilha na memória.** Os dados do relatório vêm do estado do Pinia; ao recarregar a página, é preciso carregar a planilha de novo.
- **Histórico de lotes.** A função `dashboardService.lotes()` e a rota `GET /dashboard/lotes` existem, mas o front ainda mostra só o último lote.