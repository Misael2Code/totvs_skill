# Angular, PO-UI, Tema TOTVS, Protheus-lib-core e Deploy `.app`

Guia técnico de frontend consolidando `po-theme-totvs`, `meus-pets-oficial` e diretrizes TDN TOTVS (`Protheus-lib-core` e `FwCallApp`).

---

## 1. Instalação e Configuração do Tema TOTVS (`po-theme-totvs`)

### 1.1 Dependências (`package.json`)
Pacotes principais alinhados por versão principal do Angular/PO-UI:
```json
"dependencies": {
  "@po-ui/ng-components": "^14.9.0",
  "@po-ui/ng-templates": "^14.9.0",
  "@totvs/po-theme": "^14.9.0",
  "@totvs/protheus-lib-core": "^14.1.1"
}
```
> **Nota de ciclo de vida:** O repositório público `po-theme-totvs` (`@totvs/po-theme`) possui suporte até a série `v23.x.x`. Instale compatível com a versão do `@po-ui/ng-components` do projeto (`npm i @totvs/po-theme @totvs/protheus-lib-core`).

### 1.2 Ordem Obrigatória de CSS no `angular.json`
No array `architect.build.options.styles`, a ordem **variables -> theme -> core** é obrigatória para não quebrar a cascata de tokens:
```json
"styles": [
  "node_modules/@totvs/po-theme/css/po-theme-default-variables.min.css",
  "node_modules/@totvs/po-theme/css/po-theme-default.min.css",
  "node_modules/@po-ui/style/css/po-theme-core.min.css",
  "src/styles.css"
]
```

### 1.3 Regras de Estilização e Tokens (`po-theme-custom.css`)
- **Hierarquia de tokens:** `Brand (--color-brand-01-*)` -> `Action (--color-action-*)` -> `Feedback (--color-feedback-positive|negative|warning|info-*)` -> `Component vars`.
- **Tipografia padrão:** Fonte **Nunito Sans** (`--font-family-theme`, `--font-family-theme-bold`, `--font-family-theme-extra-light`).
- **Proibições:**
  - NÃO usar valores hard-coded de cor (`#hex`, `rgb()`, `rgba()`, `hsl()`).
  - NÃO usar valores hard-coded de espaçamento/tipografia fora dos tokens/classes utilitárias do PO-UI (`po-row`, `po-xl-*`, `po-lg-*`, `po-md-*`, `po-sm-*`, `po-mb-*`).

---

## 2. Integração com `@totvs/protheus-lib-core`

### 2.1 `app.module.ts` e `appConfig.json`
1. Importar `ProtheusLibCoreModule` em `AppModule` (`src/app/app.module.ts`).
2. Manter `src/assets/data/appConfig.json` (incluído em `assets` do `angular.json`):
```json
{
  "name": "Protheus PO UI",
  "version": "1.0.0",
  "api_baseUrl": "/",
  "productLine": "Protheus"
}
```
> Em execução interna via `FwCallApp`, o `protheus-lib-core` resolve o contexto, autenticação e endpoint REST automaticamente no SmartClient/WebApp. Para desenvolvimento local via `ng serve`, ajuste `api_baseUrl` ou configure `proxy.conf.json`.

### 2.2 `ProAppConfigService` (Ciclo de Vida no Protheus)
Injetar no `AppComponent` para carregar configurações e fechar a janela nativa do Protheus:
```typescript
constructor(
  private router: Router,
  private proAppConfigService: ProAppConfigService
) {
  this.proAppConfigService.loadAppConfig();
}

closeApp(): void {
  if (this.proAppConfigService.insideProtheus()) {
    this.proAppConfigService.callAppClose(false);
  }
}
```

### 2.3 `ProJsToAdvplService` (Comunicação Bidirecional JS <-> AdvPL)
Use `ProJsToAdvplService` quando precisar enviar eventos diretos para rotinas AdvPL sem passar por endpoints REST HTTP:
```typescript
import { ProJsToAdvplService } from '@totvs/protheus-lib-core';

constructor(private proJsToAdvplService: ProJsToAdvplService) {}

enviarEventoAdvpl(payload: string): void {
  this.proJsToAdvplService.jsToAdvpl('meuEvento', payload);
}
```

### 2.4 Roteamento Inicial para `FwCallApp` (`app-routing.module.ts`)
O `TWebEngine` do Protheus carrega o app apontando para `index.html`. Sempre declare a rota `index.html`:
```typescript
const routes: Routes = [
  { path: '', redirectTo: 'index.html', pathMatch: 'full' },
  { path: 'index.html', component: HomeComponent },
  { path: 'pets', loadChildren: () => import('./features/pets/pets.module').then(m => m.PetsModule) }
];
```

---

## 3. Padrões de Arquitetura Extraídos de `meus-pets-oficial`

### 3.1 Estrutura de Pastas
```text
src/app/
├── core/toolbar/                  # Cabeçalho global (po-toolbar)
├── shared/shared.module.ts        # Reexporta PoModule e PoTemplatesModule
└── features/<recurso>/
    ├── <recurso>.module.ts        # CommonModule, SharedModule, ReactiveFormsModule, Routing
    ├── <recurso>-routing.module.ts
    ├── <recurso>.component.ts|html
    ├── <recurso>-form/            # Formulário com PoPageEditComponent + FormGroup
    └── shared/
        ├── interfaces/            # <entidade>.interface.ts, <entidade>s.interface.ts
        └── services/              # <recurso>.service.ts
```

### 3.2 Contrato de Listagem & Serviço REST (`FWAdapterBaseV2`)
- **Interface paginada:**
  ```typescript
  export interface ListaPaginada<T> {
    items: Array<T>;
    hasNext: boolean;
    remainingRecords: number;
  }
  ```
- **Serviço Angular:** Enviar `HttpParams` compatíveis com `FWAdapterBaseV2`:
  `page`, `pageSize`, `FILTER`, `FIELDS`, `SORT` para `/api/v1/<recurso>`.
- **Componentes PO-UI recomendados:**
  - Listagem: `<po-page-default>` + `<po-table>` com `[p-show-more-disabled]="!hasNextPage"` e `(p-show-more)="showMore()"`, além de `PoNotificationService` para erros/sucessos e `PoModalComponent` para detalhes rápidos.
  - Cadastro/Edição: `<po-page-edit>` com `<po-loading-overlay>`, `<po-divider>`, `<po-container>`, grid responsivo `po-row` / `po-xl-*` / `po-sm-12`, `ReactiveFormsModule` e `PoDialogService.confirm()` para exclusões.

---

## 4. Configuração de Porta REST, Automação de Build & Deploy `.app`

### 4.1 Porta Dedicada REST vs Porta Multiprotocolo do WebApp (`appserver.ini`)
Em ambientes com `MultiProtocolPort=1` (ex.: WebApp/TCP na porta `1234`), o servidor REST TLPP **não deve compartilhar a porta multiprotocolo**, pois requisições `/rest` caem no servidor estático (`Server: SD`) retornando `HTTP 404`. Configure uma porta dedicada (ex.: `8080`) com CORS habilitado:

```ini
[HTTPV11]
Enable=1
Sockets=HTTPREST

[HTTPREST]
Port=8080
URIs=HTTPURI
Security=0

[HTTPURI]
URL=/rest
PrepareIn=99,01
Instances=2,2
CORSEnable=1
AllowOrigin=*

[ONSTART]
jobs=HTTPJOB
RefreshRate=30

[HTTPJOB]
MAIN=HTTP_START
ENVIRONMENT=ENVIRONMENT
```
- **Alinhamento no Frontend:** Configurar `"serverBackend": "http://localhost:8080"` no `appConfig.json` e apontar as URLs base de `environment.ts` / `environment.prod.ts` para `http://localhost:8080/rest/api/v1/...`.

### 4.2 Regras Críticas do Pacote `.app`
- **Base Href Relativo:** Gerar build com `--base-href ./` para que o `index.html` não busque scripts na raiz `/` do servidor.
- **Compatibilidade com `dist/<app>/browser/`:** Builders modernos (`@angular/build:application`) geram o `index.html` dentro de `dist/<app>/browser/`. O `.app` (formato `.zip`) deve conter a pasta `<nome-da-aplicacao>/` com o `index.html` diretamente dentro dela (`<nome-da-aplicacao>/index.html`).
- **Extensão Permitida no VS Code:** Adicionar `".app"` na configuração `totvsLanguageServer.compiler.allowedExtensions` do VS Code; caso contrário, o compilador emitirá `[Warn] [SKIPPED] File extension ... is not in the allowed extensions list`.

### 4.3 Automação em Único Passo (PowerShell)
Executar na raiz do projeto Angular para compilar com `--base-href ./`, localizar automaticamente o `index.html` (com ou sem subpasta `browser`) e empacotar o `.app`:

```powershell
$appName = "meus-pets"
ng build --configuration production --base-href ./
if ($LASTEXITCODE -ne 0) { throw "Falha no ng build" }

$index = Get-ChildItem -Path "dist" -Filter "index.html" -Recurse | Select-Object -First 1
if (-not $index) { throw "index.html nao encontrado em dist/" }

New-Item -ItemType Directory -Path "temp_app\$appName" -Force | Out-Null
Copy-Item -Path "$($index.DirectoryName)\*" -Destination "temp_app\$appName" -Recurse -Force
Compress-Archive -Path "temp_app\$appName" -DestinationPath "$appName.zip" -Force
Move-Item -Path "$appName.zip" -Destination "dist\$appName.app" -Force
Remove-Item -Path "temp_app" -Recurse -Force
Write-Host "Pacote dist\$appName.app gerado com sucesso!" -ForegroundColor Green
```

### 4.4 Checklist Completo de Deploy no Protheus
1. **Gerar `.app`:** Rodar o script PowerShell acima e confirmar `dist/<nome-da-aplicacao>.app`.
2. **Compilar `.app` no RPO:** No VS Code (extensão **TOTVS Developer Studio**, com `.app` liberado em `allowedExtensions`), conectar ao ambiente alvo, clicar com botão direito em `<nome-da-aplicacao>.app` e selecionar **Compilar** (confirmar `[SUCCESS] Resource compiled successfully`).
3. **Limpar Cache do `app-root`:** Se for atualização de um app já aberto antes, excluir a pasta `protheus_data/http-root/app-root/<nome>_env_<environment>` para forçar a reextração dos novos bundles.
4. **Compilar Fontes Backend:** Compilar no RPO os arquivos `.tlpp` (APIs) e `.prw` (MVC + fonte chamador `FwCallApp("<nome-da-aplicacao>")`).
5. **Configurar Menu (`SIGACFG`):** Para telas novas, acessar **Configurador (`SIGACFG`) > Ambiente > Cadastros > Menu**, incluir o item apontando para a função chamadora, salvar o `.xnu` e vinculá-lo ao usuário no cadastro de usuários.
6. **Validar Execução:** Abrir o **WebApp** na porta multiprotocolo (ex.: `1234`), acessar a rotina pelo menu e confirmar o consumo das APIs REST na porta dedicada (ex.: `8080`).
