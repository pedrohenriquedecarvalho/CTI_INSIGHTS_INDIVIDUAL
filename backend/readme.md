# CTI Insights — API (Spring Boot)

Back-end do **CTI Insights**, plataforma que recebe a planilha de clientes, mostra os erros antes do envio e entrega ao dashboard apenas os dados válidos.

Esta API faz três coisas:

1. **Controla o acesso**: cadastro com aprovação de um administrador, login e token JWT.
2. **Confere de novo a planilha** que veio do navegador e encaminha só as linhas válidas ao serviço de análise em Python.
3. **Entrega o dashboard**, lendo do banco o resultado que o Python gravou.

Voltar ao [README geral do projeto](../../README.md).

---

## Índice

1. [Tecnologias](#tecnologias)
2. [Estrutura de pastas](#estrutura-de-pastas)
3. [Como as peças conversam](#como-as-peças-conversam)
4. [Acesso de usuários: cadastro, aprovação e login](#acesso-de-usuários-cadastro-aprovação-e-login)
5. [Rotas da API](#rotas-da-api)
6. [Upload da planilha e regras de validação](#upload-da-planilha-e-regras-de-validação)
7. [Dashboard](#dashboard)
8. [Formato dos erros](#formato-dos-erros)
9. [Banco de dados](#banco-de-dados)
10. [Variáveis de ambiente](#variáveis-de-ambiente)
11. [Como rodar](#como-rodar)
12. [Testando com curl](#testando-com-curl)
13. [Limitações conhecidas](#limitações-conhecidas)

---

## Tecnologias

| Tecnologia | Versão | Para que serve aqui |
|---|---|---|
| Java | 21 | Linguagem |
| Spring Boot | 4.1.1 | Base da aplicação e servidor web embutido |
| Spring Web MVC | via Boot | Controllers REST e `RestClient` (chamada ao Python) |
| Spring Security | via Boot | Filtro JWT, regras por rota e perfil, BCrypt |
| Spring Data JPA | via Boot | Entidade `Usuario` e seu repositório |
| Spring JDBC (`JdbcTemplate`) | via Boot | Leitura dos lotes e das estatísticas para o dashboard |
| Bean Validation | via Boot | `@NotBlank`, `@Email`, `@Pattern`, `@Size` nos DTOs de login e cadastro |
| JJWT | 0.12.6 | Criação e verificação do token (HS256) |
| PostgreSQL | driver JDBC | Banco de dados (Azure ou Neon) |

---

## Estrutura de pastas

```
backend/cti_insights/
├── pom.xml
├── .env.example                  # modelo das variáveis (o .env real fica fora do Git)
├── _legado/                      # entidades e CRUDs antigos, fora da compilação
└── src/main/
    ├── resources/
    │   ├── application.properties   # lê tudo de variáveis de ambiente
    │   └── schema.sql               # cria as tabelas (CREATE TABLE IF NOT EXISTS)
    └── java/com/senai/cti_insights/
        ├── CtiInsightsApplication.java
        ├── config/       # SecurityConfig (rotas, CORS, BCrypt), AdminInicial, ApiException
        ├── controller/   # AuthController, AdminUsuarioController, UploadController,
        │                 # DashboardController, ErroHandler
        ├── dto/          # records de entrada e saída (login, cadastro, upload...)
        ├── models/       # Usuario, Perfil, StatusUsuario
        ├── repository/   # UsuarioRepository
        ├── security/     # JwtService, JwtAuthenticationFilter
        └── service/      # AuthService, UsuarioService, UploadService,
                          # ClienteValidacaoService, PythonEtlService, DashboardService,
                          # Padronizacao, Colunas, Datas
```

Cada camada só chama a de baixo: o controller recebe a requisição e delega ao service; o service aplica a regra e usa repositório, `JdbcTemplate` ou o cliente do Python.

---

## Como as peças conversam

```
 Navegador (Vue)           API Java (esta pasta)                 Python (FastAPI)       PostgreSQL
 ───────────────           ─────────────────────                 ────────────────       ──────────
 valida a planilha  ──►  POST /api/uploads/validadas
                          valida de novo, descarta erros
                          POST {ETL_URL}  ─────────────────────►  limpa, calcula e
                                                                  grava o lote  ───────►  upload_lote
                                                                                          cliente, contrato
                                                                                          estatistica_lote
 mostra os gráficos ◄──  GET /api/dashboard  ◄────────────────────────────────────────── lê o resultado
```

Divisão de responsabilidades:

- **Java** grava apenas a tabela `usuario`. Para o resto, só encaminha dados ao Python e lê o resultado.
- **Python** cria o lote, padroniza os textos, calcula as estatísticas e grava no banco.
- O navegador nunca é considerado confiável: tudo o que ele já validou é validado outra vez aqui.

---

## Acesso de usuários: cadastro, aprovação e login

O sistema não deixa qualquer pessoa entrar só por ter se cadastrado. Todo cadastro novo passa por aprovação.

**Status de uma conta** (`StatusUsuario`):

| Status | Significado |
|---|---|
| `PENDENTE` | Cadastrou-se e espera o administrador. Não consegue entrar. |
| `APROVADO` | Pode entrar e usar o sistema. |
| `BLOQUEADO` | Acesso negado, mesmo que já tenha um token. |

**Perfis** (`Perfil`): `USER` (usuário comum) e `ADMIN` (aprova e bloqueia contas).

### Passo a passo

1. `POST /api/auth/register` cria a conta como `USER` + `PENDENTE`. O cadastro público **nunca** cria um ADMIN.
2. O ADMIN lista os pendentes (`GET /api/admin/usuarios?status=PENDENTE`) e aprova ou bloqueia (`PATCH /api/admin/usuarios/{id}/status`). No front, isso acontece na tela **/usuarios**.
3. `POST /api/auth/login` confere e-mail e senha. Se a conta estiver `PENDENTE` ou `BLOQUEADO`, o login recusa com `403` e uma mensagem explicando o motivo.
4. Com a conta `APROVADO`, a API devolve um token JWT para ser enviado nas próximas chamadas.

### Primeiro administrador

Como só um ADMIN aprova contas, alguém precisa existir antes. Na primeira subida, a classe `AdminInicial` cria um administrador já `APROVADO` a partir de `ADMIN_EMAIL` e `ADMIN_PASSWORD`. Se esse e-mail já existe, nada é recriado. **Troque a senha padrão em produção.**

### Regras de segurança aplicadas

- Senha guardada com **BCrypt** (custo 10); só o hash vai para o banco.
- Senha do cadastro: de 8 a 72 caracteres, com pelo menos uma letra e um número (o BCrypt só lê os primeiros 72 bytes, e a API também confere isso em bytes).
- Login com e-mail inexistente e com senha errada devolvem **a mesma mensagem**, para não revelar quem tem conta.
- O administrador não pode alterar o próprio acesso (evita se bloquear sem querer).
- Respostas de usuário usam `UsuarioResponse`, que nunca inclui senha nem hash.
- Sessão **stateless** e CSRF desligado: a identidade viaja no token, sem cookie.

### Token JWT

| Item | Valor |
|---|---|
| Algoritmo | HMAC-SHA256 |
| `sub` | e-mail do usuário |
| Claim extra | `perfil` (`USER` ou `ADMIN`) |
| Validade | `JWT_EXPIRATION_MINUTES`, padrão 480 (8 horas) |
| Segredo | `JWT_SECRET`, mínimo 32 caracteres. Com segredo menor, a aplicação **não sobe**. |

A cada requisição, o `JwtAuthenticationFilter` valida a assinatura, **busca o usuário no banco** e só autentica se o status for `APROVADO`. Por isso, bloquear uma conta derruba o acesso na hora, mesmo com token ainda dentro da validade.

### Quem acessa o quê (`SecurityConfig`)

| Regra | Rotas |
|---|---|
| Pré-requisição do CORS liberada | `OPTIONS /**` |
| Públicas | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/health`, `GET /api/publico` |
| Somente ADMIN | `/api/admin/**` |
| Qualquer usuário logado | todo o resto |

Sem token em rota privada a resposta é `401`; com token mas sem permissão, `403`.

**CORS:** só as origens listadas em `CORS_ORIGINS` (separadas por vírgula) podem chamar a API pelo navegador.

---

## Rotas da API

Todas começam com `/api`. As rotas marcadas como "logado" exigem `Authorization: Bearer <token>`.

| Método | Rota | Acesso | O que faz |
|---|---|---|---|
| GET | `/api/health` | público | Confere se a API está no ar: `{"status":"ok"}` |
| GET | `/api/publico` | público | Rota de teste sem login |
| GET | `/api/privado` | logado | Rota de teste: confirma que o token é válido |
| POST | `/api/auth/register` | público | Cria a conta como `PENDENTE` (`201`) |
| POST | `/api/auth/login` | público | Devolve `{token, tipo, expiraEmSegundos, usuario}` |
| GET | `/api/auth/me` | logado | Dados de quem está logado |
| GET | `/api/admin/usuarios` | ADMIN | Lista usuários; filtro opcional `?status=PENDENTE` |
| PATCH | `/api/admin/usuarios/{id}/status` | ADMIN | Muda o status: `{"status":"APROVADO"}` ou `"BLOQUEADO"` |
| POST | `/api/uploads/validadas` | logado | Valida as linhas e encaminha as válidas ao Python (`201`) |
| GET | `/api/dashboard` | logado | Estatísticas do último lote processado; `?loteId=3` para um lote específico |
| GET | `/api/dashboard/lotes` | logado | Os 20 lotes mais recentes |

---

## Upload da planilha e regras de validação

O front lê o Excel, marca os erros e envia **somente as linhas aprovadas**. Mesmo assim, o `UploadService` repete a validação antes de falar com o Python.

### Corpo da requisição (`POST /api/uploads/validadas`)

```json
{
  "arquivoNome": "dados.xlsx",
  "descartadas": 6,
  "linhas": [
    {
      "numeroLinha": 2,
      "codigoCliente": "CLI-001",
      "nomeCliente": "Padaria Sol",
      "consultor": "Ana Souza",
      "segmento": "Comércio",
      "nivelCliente": "A",
      "faturamentoAnual": "1850000.00",
      "servicosContratados": "Internet Dedicada; Firewall",
      "dataContratacao": "2024-03-15",
      "cidade": "Recife",
      "uf": "PE"
    }
  ]
}
```

`descartadas` é quantas linhas com erro o front deixou de fora; esse número entra na contagem do lote para o relatório.

### Resposta de sucesso (`201`)

```json
{
  "arquivoNome": "dados.xlsx",
  "status": "PROCESSADO",
  "totalLinhas": 38,
  "linhasValidas": 32,
  "linhasInvalidas": 6,
  "rejeitadas": ["Linha 9: nivel_cliente: 'D' inválido (use A, B ou C)"]
}
```

### O que acontece em cada envio

1. Rejeita lista vazia (`400`) e lista acima do limite (`422`, padrão 5000 linhas, configurável em `UPLOAD_MAX_LINHAS`).
2. Limpa o nome do arquivo (remove caminhos e caracteres de controle, máximo de 255 caracteres).
3. Valida cada linha. Linhas com **erro** ficam de fora e voltam em `rejeitadas`; linhas com **aviso** seguem normalmente.
4. Se nenhuma linha for válida, responde `422`.
5. Envia as válidas ao Python (`POST {ETL_URL}`, com o cabeçalho `X-ETL-Key` se `ETL_KEY` estiver preenchida). O Python cria o lote e grava no banco.

### Regras por coluna (`ClienteValidacaoService`)

**Erros** (a linha é rejeitada):

| Coluna | Regra |
|---|---|
| Obrigatórias | `codigo_cliente`, `nome_cliente`, `consultor`, `segmento`, `nivel_cliente`, `faturamento_anual`, `servicos_contratados` e `data_contratacao` não podem ficar vazias |
| Tamanho máximo | código 60, nome 255, consultor 120, segmento 80, nível 20, serviços 400, cidade 120, UF 10 |
| `codigo_cliente` | só letras, números, `-` e `_`; **não pode repetir** (sem diferenciar maiúsculas; a primeira ocorrência vale, as seguintes são rejeitadas) |
| `segmento` | precisa ser reconhecido: Indústria, Comércio, Serviços, Saúde, Educação ou Tecnologia (aceita variações como `IND.` ou `industria`) |
| `nivel_cliente` | A, B ou C |
| `faturamento_anual` | número, não negativo e abaixo de 1 trilhão; aceita `1850000`, `1.850.000,50` e `R$ 1.850.000,50` |
| `servicos_contratados` | ao menos um serviço, separados por `;` |
| `data_contratacao` | `dd/mm/aaaa` ou `aaaa-mm-dd`, data real e a partir de 1990 |
| `uf` | opcional, mas se vier precisa ter 2 letras |

**Avisos** (a linha segue, mas o usuário é informado):

- espaços extras removidos;
- segmento, consultor ou nível que serão padronizados (ex.: `ana souza` → `Ana Souza`, `a` → `A`);
- faturamento zerado;
- data no futuro;
- possível cliente repetido com outro código (mesmo nome, faturamento e data).

> A padronização de texto de fato (`IND.` → `Indústria`, etc.) é feita pelo ETL em Python. O Java só detecta e avisa.

### Respostas de erro do upload

| Situação | Status |
|---|---|
| Nenhuma linha enviada | `400` |
| Acima do limite de linhas, ou nenhuma linha válida | `422` |
| Python respondeu com erro | `502` (a mensagem traz o status e o corpo devolvidos por ele) |
| Python desligado ou `ETL_URL` errada | `503` |

O tempo máximo de espera pelo Python é de 5 minutos, para suportar planilhas grandes.

---

## Dashboard

O `DashboardService` só **lê** o que o Python gravou:

- sem `loteId`, devolve o último lote com status `PROCESSADO` (ou, se não houver, o último enviado);
- com `?loteId=N`, devolve aquele lote;
- se não existir nenhum lote, responde `404` com uma mensagem pedindo para enviar uma planilha.

A resposta tem o formato `{ lote, geradoEm, estatisticas }`. O PostgreSQL já monta o JSON (`json_build_object`), e a API apenas o repassa; por isso o campo `estatisticas` chega exatamente como o Python o gravou. O formato desse JSON está descrito em [`docs/CONTRATO.md`](../../docs/CONTRATO.md).

---

## Formato dos erros

Todo erro volta como JSON com a chave `erro`; erros de validação de campos trazem também `campos`:

```json
{ "erro": "Verifique os campos informados.", "campos": { "senha": "Use de 8 a 72 caracteres com letras e números" } }
```

O `ErroHandler` (`@RestControllerAdvice`) cobre: erros de negócio (`ApiException`), campos inválidos, JSON malformado, método não permitido, rota inexistente, `401`, `403` e qualquer erro inesperado (`500`, sem expor detalhes internos).

---

## Banco de dados

As tabelas são criadas pelo `schema.sql` ao ligar a aplicação (`CREATE TABLE IF NOT EXISTS`). O Hibernate está com `ddl-auto=none`: ele não cria nem altera nada, para não misturar as tabelas do Java com as que o Python grava.

| Tabela | Quem grava | Conteúdo |
|---|---|---|
| `usuario` | Java | Contas: nome, e-mail único, `senha_hash`, `perfil`, `status`, `criado_em` |
| `upload_lote` | Python | Um registro por planilha enviada, com status e contagens |
| `cliente`, `contrato` | Python | Clientes válidos e os serviços que contrataram |
| `consultor`, `segmento`, `servico` | Python | Tabelas de apoio, sem repetição |
| `estatistica_lote` | Python | JSON com as contas do dashboard, um por lote |

A pasta `_legado/` guarda as entidades e CRUDs de uma versão anterior. Elas ficam fora da compilação porque as tabelas `cliente`, `consultor` e `servico` têm colunas diferentes das que o Python grava.

---

## Variáveis de ambiente

O `application.properties` não contém segredos. Os valores vêm do arquivo `.env` desta pasta (copie de `.env.example`), que está no `.gitignore`.

| Variável | Obrigatória | Padrão | Descrição |
|---|---|---|---|
| `DB_URL` | não | `jdbc:postgresql://localhost:5432/ctiinsights` | URL JDBC. No Azure: `...postgres.database.azure.com:5432/BANCO?sslmode=require` |
| `DB_USER` | **sim** | | Usuário do banco |
| `DB_PASSWORD` | **sim** | | Senha do banco |
| `JWT_SECRET` | recomendada | valor de exemplo | Segredo do token, mínimo 32 caracteres. **Defina um próprio fora do ambiente de estudo.** |
| `JWT_EXPIRATION_MINUTES` | não | `480` | Validade do token |
| `CORS_ORIGINS` | não | `http://localhost:5173` | Origens do front, separadas por vírgula |
| `ADMIN_NOME` / `ADMIN_EMAIL` / `ADMIN_PASSWORD` | não | `Administrador` / `admin@cti.local` / `Admin@12345` | Administrador criado na primeira subida. **Troque a senha.** |
| `UPLOAD_MAX_LINHAS` | não | `5000` | Limite de linhas por planilha |
| `ETL_URL` | não | `http://localhost:8000/etl` | Endereço do ETL em Python |
| `ETL_KEY` | não | vazio | Chave enviada em `X-ETL-Key`; deve ser igual ao `ETL_API_KEY` do Python |
| `SERVER_PORT` | não | `8080` | Porta da API |

Sem `DB_USER` ou `DB_PASSWORD` a aplicação não inicia.

---

## Como rodar

**Pré-requisitos:** JDK 21, um PostgreSQL acessível e o serviço Python (`analytics-python`) rodando para o upload funcionar.

```bash
cd backend/cti_insights

# 1. Configuração: copie o modelo e preencha banco, JWT_SECRET e administrador
cp .env.example .env          # Windows: copy .env.example .env

# 2. Suba a API
mvn spring-boot:run           # ou ./mvnw spring-boot:run
```

Confira em `http://localhost:8080/api/health`. Na primeira subida as tabelas são criadas e o administrador inicial é cadastrado.

Para gerar o `.jar`:

```bash
mvn clean package -DskipTests
java -jar target/cti_insights-0.0.1-SNAPSHOT.jar
```

O `-DskipTests` é necessário porque o teste padrão (`CtiInsightsApplicationTests`) sobe a aplicação inteira e precisa de banco configurado.

Ordem completa para rodar o projeto: Python (porta 8000) → esta API (porta 8080) → front (porta 5173).

---

## Testando com curl

```bash
API=http://localhost:8080/api

# API no ar
curl $API/health

# Cadastro: a conta fica PENDENTE
curl -X POST $API/auth/register -H "Content-Type: application/json" \
     -d '{"nome":"Maria Teste","email":"maria@teste.com","senha":"senha1234"}'

# Login ainda não funciona: 403 "aguarda a liberação do administrador"
curl -i -X POST $API/auth/login -H "Content-Type: application/json" \
     -d '{"email":"maria@teste.com","senha":"senha1234"}'

# Login do admin inicial (use os valores do seu .env)
TOKEN=$(curl -s -X POST $API/auth/login -H "Content-Type: application/json" \
     -d '{"email":"admin@cti.local","senha":"Admin@12345"}' \
     | python -c "import sys,json;print(json.load(sys.stdin)['token'])")

# Lista os pendentes e aprova (troque 2 pelo id que apareceu)
curl $API/admin/usuarios?status=PENDENTE -H "Authorization: Bearer $TOKEN"
curl -X PATCH $API/admin/usuarios/2/status -H "Authorization: Bearer $TOKEN" \
     -H "Content-Type: application/json" -d '{"status":"APROVADO"}'

# Sem token em rota privada: 401
curl -i $API/dashboard

# Dashboard com token
curl $API/dashboard -H "Authorization: Bearer $TOKEN"
```

---

## Limitações conhecidas

- O corpo de `POST /api/uploads/validadas` não usa `@Valid`; a validação das linhas é feita manualmente pelo `ClienteValidacaoService`.
- O serviço de análise em Python é uma dependência externa: sem ele ligado, o upload responde `503`.
- O teste automatizado existente só verifica se a aplicação sobe e depende de banco.