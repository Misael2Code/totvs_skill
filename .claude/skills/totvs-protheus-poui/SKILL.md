---
name: totvs-protheus-poui
description: Desenvolvimento full-stack TOTVS Protheus (AdvPL/TLPP) + Angular + PO-UI. Ativar ao criar ou manter fontes AdvPL/TLPP, APIs REST com FWAdapterBaseV2, consultas a tabelas/campos/índices do dicionário (SX2/SX3/SIX) ou funções AdvPL, interfaces Angular com PO-UI, tema TOTVS (@totvs/po-theme), integração @totvs/protheus-lib-core (ProAppConfigService, ProJsToAdvplService, appConfig.json) e empacotamento/deploy .app via FwCallApp.
---

# TOTVS Protheus (AdvPL/TLPP) + Angular PO-UI

Skill consolidada com padrões do projeto de referência `meus-pets-oficial`, tema `@totvs/po-theme`, bases offline (`catalogo_funcoes_advpl`, `dicionario_dados_protheus`) e diretrizes oficiais do TDN TOTVS.

## Arquitetura Integrada

```text
[SmartClient / WebApp] -> FwCallApp("<app>")
   └── TWebEngine carrega <app>.app (ZIP compilado no RPO)
         └── Frontend Angular + PO-UI (@totvs/po-theme + @totvs/protheus-lib-core)
               ├── appConfig.json + ProAppConfigService + ProJsToAdvplService
               └── HTTP REST (/api/v1/...) -> AppServer Protheus
                     └── Backend TLPP (Controller -> Service -> Data : FWAdapterBaseV2 / MVC)
```

## Regras de Ouro

### Backend (AdvPL / TLPP)
- **Headers e Escopo:** Em arquivos `.tlpp`, usar `#include "tlpp-core.th"` e `#include "tlpp-rest.th"`, declarar `namespace <modulo>`, tipagem forte (`as Character`, `as Numeric`, `as Logical`, `as Json`, `as Object`, `as Array`) e JSON nativo (`JsonObject():New()`).
- **Exceções e REST:** Usar `TRY / CATCH oError / ENDTRY` (`ErrorClass()` / `throw`), anotações `@Get`, `@Post`, `@Put`, `@Delete` e objeto nativo `oRest` (`setKeyHeaderResponse`, `setStatusCode`, `setResponse`) ou `SetRestFault()`.
- **Camadas e FWAdapterBaseV2:** Separar em `Controller` -> `Service` -> `Data`. Para listagens paginadas, ordenação, seleção de campos e filtros OData (`page`, `pageSize`, `filter`, `fields`, `sort`), herdar obrigatoriamente de `FWAdapterBaseV2` (`_Super:new(cVerb, .T.)`).
- **Banco e Dicionário:** Sempre usar `FWxFilial("<ALIAS>")`, `RetSqlName("<ALIAS>")`, `TamSX3()`, filtro `D_E_L_E_T_ = ' '` e persistência via MVC (`FWLoadModel` + `VldData()` + `CommitData()`).
- **Encoding TDS-VSCode:** Fontes `.prw`/`.tlpp` devem preservar codepage **Windows-1252** (`cp1252`).

### Frontend (Angular / PO-UI / Protheus-lib-core)
- **Tema TOTVS (`angular.json`):** Manter estritamente a ordem de CSS `variables -> theme -> core -> styles.css` (`@totvs/po-theme` + `@po-ui/style`). Nunca usar cores hex/rgb, fontes ou espaçamentos hard-coded; usar tokens CSS do tema.
- **Protheus-lib-core:** Importar `ProtheusLibCoreModule` no `AppModule`, manter `src/assets/data/appConfig.json`, chamar `proAppConfigService.loadAppConfig()` na inicialização e `callAppClose(false)` ao sair. Usar `ProJsToAdvplService` para mensageria direta JS <-> AdvPL quando necessário.
- **Roteamento `FwCallApp`:** Mapear `{ path: '', redirectTo: 'index.html', pathMatch: 'full' }` e `{ path: 'index.html', component: HomeComponent }` para evitar erro de rota na abertura pelo `TWebEngine`.
- **Consumo de API:** Tipar respostas paginadas com `{ items: T[], hasNext: boolean, remainingRecords: number }` compatível com `FWAdapterBaseV2`.

### Empacotamento, Porta REST e Deploy (`FwCallApp`)
1. **Separar Porta REST vs WebApp (`appserver.ini`):** Quando `MultiProtocolPort=1` estiver ativo na porta do SmartClient/WebApp (ex.: `1234`), configurar o REST TLPP em uma **porta dedicada** (ex.: `8080`) com `[HTTPV11]` (`Sockets=HTTPREST`), `[ONSTART]` / `[HTTPJOB]` (`MAIN=HTTP_START`), `Security=0` (em testes locais) e `CORSEnable=1` / `AllowOrigin=*` no `[HTTPURI]`. Garantir que `appConfig.json` e `environment.ts` apontem para `http://localhost:8080/rest`.
2. **Build com Base Href Relativo:** Executar `ng build --configuration production --base-href ./` (obrigatório para o `TWebEngine` resolver bundles JS/CSS dentro de `/app-root/<app>/`).
3. **Empacotamento `.app` (Compatível com Angular 17+):** Localizar o diretório onde o `index.html` foi gerado (raiz de `dist/<app>/` ou subpasta `dist/<app>/browser/`), copiar o conteúdo para `<app>/`, compactar em **`.zip`** (nunca `.rar`) e renomear para `<nome-da-aplicacao>.app`.
4. **Liberar Extensão `.app` no TDS-VSCode:** Garantir que `.app` esteja incluído em `totvsLanguageServer.compiler.allowedExtensions` nas configurações do VS Code (sem isso, o compilador ignora o arquivo com `[SKIPPED]`) e compilar `<nome-da-aplicacao>.app`, APIs `.tlpp` e fonte chamador `.prw` no RPO.
5. **Limpar Cache do `app-root` ao Atualizar:** Ao redeployar uma versão alterada do `.app`, excluir a pasta extraída `protheus_data/http-root/app-root/<app>_env_<environment>` (ou forçar `Ctrl + Shift + R` no navegador) para evitar cache de bundles antigos.
6. **Menu e Chamada:** No fonte chamador, invocar `FwCallApp("<nome-da-aplicacao>")` **exatamente sem a extensão `.app`** e cadastrar a função no menu via `SIGACFG`.


---

## Protocolo de Entrega Sem Pontas Soltas (OBRIGATÓRIO)

**REGRA INEGOCIÁVEL:** Toda vez que você criar ou modificar qualquer tela, rotina, componente ou API nesta stack, **encerre obrigatoriamente sua resposta** com o bloco de status abaixo, preenchido de forma objetiva e específica para o que foi alterado:

```markdown
---
### Status da Entrega
1. **Etapa Atual:** <Resumo objetivo do que acabou de ser criado/alterado no Backend TLPP e/ou Frontend Angular>.
2. **Próximos Passos para Rodar no Protheus:**
   1. Gerar o build e empacotar o `.app` (`ng build` + `.zip` renomeado para `<nome>.app` — informar comando exato se houver alteração no frontend).
   2. No VS Code (TOTVS Developer Studio), confirmar que `.app` está em `totvsLanguageServer.compiler.allowedExtensions` e compilar no RPO o arquivo `<nome>.app` (se frontend alterado) e os fontes Backend modificados/criados (`.tlpp`/`.prw`).
   3. Confirmar que o fonte chamador executa `FwCallApp("<nome>")` (sem `.app`) e está compilado no RPO.
   4. *(Se for tela/rotina nova)* Cadastrar a função chamadora no menu pelo módulo `SIGACFG`.
   5. Validar a abertura da rotina no WebApp/SmartClient (excluindo `http-root/app-root/<nome>_env_<environment>` se houver cache antigo) e confirmar no `appserver.ini` que o serviço REST está ativo em **porta dedicada diferente da porta multiprotocolo do WebApp** (ex.: WebApp na `1234` e REST na `8080` com CORS habilitado), alinhada com `appConfig.json` / `environment.ts`.
```

---

## Referências Sob Demanda (Carregar Apenas Quando Necessário)

Não carregue os arquivos abaixo preventivamente. Leia apenas o arquivo pertinente à tarefa atual:

- **Backend, TLPP, FWAdapterBaseV2, FwCallApp e Consultas Offline (Funções AdvPL & SX2/SX3/SIX):**
  Leia [advpl-tlpp-e-dicionario.md](references/advpl-tlpp-e-dicionario.md) ao criar/alterar APIs REST, rotinas AdvPL/TLPP, queries SQL ou consultar tabelas/campos/índices e sintaxe de funções nativas.
- **Frontend Angular, PO-UI, Tema TOTVS, Protheus-lib-core e Automação de Build/Deploy `.app`:**
  Leia [angular-poui-e-libcore.md](references/angular-poui-e-libcore.md) ao criar/alterar telas Angular/PO-UI, configurar `po-theme`, integrar `protheus-lib-core` ou gerar scripts de build/deploy `.app`.
