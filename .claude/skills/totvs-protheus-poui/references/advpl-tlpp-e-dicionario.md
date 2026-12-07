# AdvPL / TLPP, FWAdapterBaseV2, FwCallApp e Bases Offline

Guia técnico de backend Protheus consolidando `catalogo_funcoes_advpl`, `dicionario_dados_protheus`, `meus-pets-oficial/Backend` e diretrizes TDN TOTVS.

---

## 1. Como Consultar as Bases Locais Offline (Economia de Tokens)

Quando as pastas de referência offline (`dicionario_dados_protheus/` e `catalogo_funcoes_advpl/`) estiverem disponíveis no workspace local, **NUNCA leia arquivos inteiros**. Use busca pontual via terminal (`rg`, `Select-String` ou script curto). Caso não existam no projeto atual, aplique os padrões de dicionário/funções documentados abaixo ou consulte diretamente o ambiente Protheus.

### 1.1 Catálogo de Funções AdvPL (`catalogo_funcoes_advpl/`)
- **Interface humana:** `documentacao_advpl.html` (arquivo único autocontido com 250 funções) ou `catalogo_advpl/index.html`.
- **Dados modulares (`catalogo_advpl/dados/*.js`):**
  - `ambiente_debug.js` (12), `arquivos.js` (15), `arrays.js` (18), `banco_dados.js` (38), `datas.js` (26), `framework_fw.js` (22), `integracoes_web.js` (10), `matematica.js` (8), `mensagens_telas.js` (32), `relatorios.js` (10), `sistema_tipos.js` (23), `strings.js` (36).
- **Schema de cada objeto em `window.FUNCOES_ADVPL`:**
  `{ nome, categoria, sintaxe, retorno, descricaoCurta, descricaoDetalhada, parametros: [{ nome, tipo, descricao, opcional }], exemplo }`
- **Consulta rápida via PowerShell:**
  ```powershell
  Select-String -Path "catalogo_funcoes_advpl\catalogo_advpl\dados\*.js" -Pattern 'nome:\s*"FWxFilial"' -Context 0,15
  ```

### 1.2 Dicionário de Dados Protheus (`dicionario_dados_protheus/`)
Reúne **10.816 tabelas**, **177.370 campos** e **25.461 índices** em dois formatos:
1. **CSVs brutos (`bruto/*.rpt`, separador `;`):**
   - `SX2990.rpt`: `tabela;descricao;modo;unica`
   - `SX3990.rpt`: `tabela;ordem;campo;tipo;tamanho;decimal_qtd;titulo;descricao;contexto;f3;obrigat`
   - `SIX990.rpt`: `tabela;ordem;chave;descricao`
2. **JS indexados (`dados/`):**
   - `tabelas_indice.js`: `var TABELAS_INDICE = [{ tabela, descricao, modo, unica, qtdCampos, camposNomes }]`
   - `detalhes_<LETRA>.js` (ex.: `detalhes_S.js`, `detalhes_A.js`, ..., `detalhes_OUTROS.js`): `var DETALHES_<LETRA> = { "<TAB>": { tabela, descricao, modo, unica, campos: [{ ordem, campo, tipo, tipoAbrev, tamanho, decimal, titulo, descricao, contexto, f3, obrigat }], indices: [{ ordem, chave, descricao }] } }`
- **Nomenclatura padrão Protheus:**
  - Tabelas `Sxx` (ex.: `SA1` Clientes, `SB1` Produtos, `SC5` Pedidos de Venda, `SE1` Títulos a Receber) usam prefixo sem o `S` nos campos (`A1_FILIAL`, `A1_COD`, `B1_COD`, `C5_NUM`).
  - Tabelas customizadas `Zxx`/`SZx` (ex.: `ZSA` Pets, `ZSB` Tutores em `meus-pets-oficial`) usam prefixo completo (`ZSA_FILIAL`, `ZSA_ID`, `ZSB_ID`).
  - Modo de compartilhamento SX2: `"C"` (Compartilhado) ou `"E"` (Exclusivo).
- **Consulta rápida sem estourar contexto (PowerShell nos `.rpt`):**
  ```powershell
  # Cabeçalho SX2 e índices SIX de uma tabela (ex: SA1)
  Select-String -Path "dicionario_dados_protheus\bruto\SX2990.rpt" -Pattern "^SA1;"
  Select-String -Path "dicionario_dados_protheus\bruto\SIX990.rpt" -Pattern "^SA1;"
  # Campos SX3 de uma tabela (ou busca reversa por nome de campo)
  Select-String -Path "dicionario_dados_protheus\bruto\SX3990.rpt" -Pattern "^SA1;|;A1_CGC;"
  ```

---

## 2. Boas Práticas TLPP vs AdvPL

| Recurso | AdvPL Clássico (`.prw`) | TLPP Moderno (`.tlpp`) |
| --- | --- | --- |
| **Includes** | `#include "TOTVS.CH"`, `#include "FWMVCDEF.CH"` | `#include "tlpp-core.th"`, `#include "tlpp-rest.th"` |
| **Escopo** | `User Function` / `Static Function` globais | `namespace <modulo>` evitando colisão no RPO |
| **Tipagem** | Dinâmica (`Local xVar`) | Tipagem forte (`as Character`, `as Numeric`, `as Logical`, `as Json`, `as Object`, `as Array`) |
| **JSON** | Manipulação manual / `FWJsonSerialize` | Nativo com `JsonObject():New()`, `:FromJson()`, `:GetNames()` |
| **Exceções** | `Begin Sequence / Recover / End Sequence` | `TRY / CATCH oError / ENDTRY` com `ErrorClass():New()` e `throw` |
| **REST** | `WSRESTFUL` / `WSMETHOD` | Anotações `@Get`, `@Post`, `@Put`, `@Delete` + objeto global `oRest` |

> **Encoding obrigatório (TDS-VSCode):** Manter arquivos `.prw` e `.tlpp` em **Windows-1252 (`cp1252`)**; não converter para UTF-8 sem solicitação explícita.

### Exemplo Canônico de Endpoint TLPP com `TRY/CATCH`
```tlpp
#include "tlpp-core.th"
#include "tlpp-rest.th"

namespace meuapp.api

Class ExemploController
    Public Method new() as Object

    @Get("/api/v1/exemplo")
    Public Method get() as Logical

    @Post("/api/v1/exemplo")
    Public Method post() as Logical
EndClass

Method new() as Object Class ExemploController
Return self

Method get() as Logical Class ExemploController
    Local oError as Object
    Local oService as Object

    oRest:setKeyHeaderResponse("Content-Type", "application/json; charset=utf-8")

    TRY
        oService := ExemploService():new()
        oRest:setStatusCode(200)
        oRest:setResponse(oService:get(...))
    CATCH oError
        oRest:setStatusCode(500)
        oRest:setResponse('{"code":500,"message":"' + FwHttpEncode(oError:description) + '"}')
        Return .F.
    ENDTRY
Return .T.
```

---

## 3. Padrão REST em 3 Camadas com `FWAdapterBaseV2`

Baseado no padrão TDN (`09. FWAdapterBaseV2`) e no projeto `meus-pets-oficial/Backend`:

1. **`<Entidade>.controller.tlpp`:**
   - Anotações `@Get("/api/v1/<recurso>")`, `@Get("/api/v1/<recurso>/:id")`, `@Post`, `@Put`, `@Delete`.
   - Extrai query params (`page`, `pageSize`, `filter`, `fields`, `sort`) via `oRest:getQueryRequest():GetJsonText(...)`, path params via `oRest:getPathParamsRequest()['id']` e body via `oRest:getBodyRequest()` + `jBody:FromJson(cBody) == Nil`.
   - Define `Content-Type: application/json; charset=utf-8` e delega ao `Service`.
2. **`<Entidade>.service.tlpp`:**
   - Instancia `<Entidade>Data():new("<VERBO>")`.
   - No `GET`: executa `:get(...)`; se `oData:lOk`, lê `oData:gtJsonObjResponse()` (ou `GetJSON()`); quando houver `cId`, retorna `jResponse['items'][1]` se existir; em erro, chama `SetRestFault(oData:GetCode(), oData:GetMessage())`.
3. **`<Entidade>.data.tlpp` (`From FWAdapterBaseV2`):**
   - Construtor: `_Super:new(cVerb, .T.)`.
   - `AddMapFields(self)`: mapeia propriedade JSON <-> campo Protheus, usando `TamSX3("<CAMPO>")[1]`.
     ```tlpp
     oSelf:AddMapFields("id",   "ZSA_ID",   .T., .T., { "ZSA_ID",   "C", TamSX3("ZSA_ID")[1],   0 })
     oSelf:AddMapFields("name", "ZSA_NAME", .T., .F., { "ZSA_NAME", "C", TamSX3("ZSA_NAME")[1], 0 })
     ```
   - Configuração OData & SQL no método `get(...)`:
     - `SetUrlFilter({ {"FILTER", cFilter} })` se `!Empty(cFilter)`
     - `SetFields(cFields)` se `!Empty(cFields)`
     - `SetOrderQuery(cSort)` se `!Empty(cSort)`
     - `SetPage(nPage)` e `SetPageSize(nPageSize)`
     - `SetQuery("SELECT #QueryFields# FROM " + RetSqlName("ZSA") + " ZSA WHERE #QueryWhere#")`
     - `SetWhere("ZSA_FILIAL = '" + FWxFilial("ZSA") + "' AND D_E_L_E_T_ = ' '")`
     - `SetOrder("ZSA_FILIAL, ZSA_ID")`
     - `If ::Execute()` -> `::FillGetResponse()` (sempre restaurar área com `FwGetArea()` / `RestArea()`).
   - **Persistência (POST/PUT/DELETE):** Usar `tHashMap` para mapear JSON -> campos SX3, localizar registro em PUT/DELETE com `FWxFilial(cAlias) + cId` e gravar via MVC (`FWLoadModel`, `SetOperation(MODEL_OPERATION_*)`, `Activate`, `SetValue`, `VldData() .And. CommitData()`, retornando `400` com `oModel:GetErrorMessage()` em falha). Usar `FwHttpEncode(RTrim(...))` nas strings de resposta.

---

## 4. Função Chamadora com `FwCallApp`

O arquivo `.prw` chamador deve apenas invocar `FwCallApp` passando o **nome exato do pacote `.app` sem a extensão**:

```advpl
#include "TOTVS.CH"

/*/{Protheus.doc} callMeuApp
    Abre a aplicação Angular/PO-UI empacotada em <meu-app>.app
/*/
User Function callMeuApp()
    FwCallApp("meu-app") // Corresponde a meu-app.app compilado no RPO
Return Nil
```

- **Sintaxe completa TDN:** `FwCallApp( cApp, [oOwner], [oEngine], [oChannel], [cHost], [cSource] )`.
- **Atenção:** Se o menu do `SIGACFG` chamar função do tipo `U_`, declare como `User Function` (ou `Function` caso configurado como função padrão no menu, como `Function callMeusPets()` em `meus-pets-oficial/Backend/callMeusPets.prw`).
