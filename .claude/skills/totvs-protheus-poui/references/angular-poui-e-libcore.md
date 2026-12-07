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

## 4. Automação de Build & Checklist de Deploy no Protheus

### 4.1 Regra Crítica do Pacote `.app`
- Gerar build com `ng build` (gera `dist/<nome-da-aplicacao>/`).
- Compactar **obrigatoriamente em formato `.zip`** (NUNCA `.rar`, `.7z` ou `.tar`).
- No `meus-pets-oficial.app`, o arquivo `.zip` contém a pasta `<nome-da-aplicacao>/` com `index.html`, bundles `.js`, `.css` e `assets/data/appConfig.json` dentro dela, renomeado para `<nome-da-aplicacao>.app`.

### 4.2 Automação em Único Passo (PowerShell e `package.json`)

**Script `package.json` multiplataforma (com `bestzip` ou PowerShell no Windows):**
```json
"scripts": {
  "build": "ng build",
  "build:app": "ng build --configuration production && powershell -NoProfile -Command \"Compress-Archive -Path 'dist/meu-app' -DestinationPath 'Backend/meu-app.zip' -Force; Move-Item -Path 'Backend/meu-app.zip' -Destination 'Backend/meu-app.app' -Force\""
}
```

**Comando PowerShell direto (executar na raiz do projeto Angular):**
```powershell
$appName = "meu-app"
ng build --configuration production
if ($LASTEXITCODE -ne 0) { throw "Falha no ng build" }
$zipPath = "Backend\$appName.zip"
$appPath = "Backend\$appName.app"
if (Test-Path $zipPath) { Remove-Item $zipPath -Force }
if (Test-Path $appPath) { Remove-Item $appPath -Force }
Compress-Archive -Path "dist\$appName" -DestinationPath $zipPath -Force
Rename-Item -Path $zipPath -NewName "$appName.app"
```
> **Dica Node.js puro (alternativa sem PowerShell):** usar `archiver` ou `adm-zip` em um script `scripts/pack-app.mjs` chamando `execSync('ng build --configuration production', { stdio: 'inherit' })` e gravando `Backend/<appName>.app` diretamente no formato ZIP.

### 4.3 Checklist Completo de Deploy no Protheus
1. **Gerar `.app`:** Rodar `npm run build:app` (ou o script PowerShell acima) e confirmar a geração de `Backend/<nome-da-aplicacao>.app`.
2. **Compilar `.app` no RPO:** No VS Code (extensão **TOTVS Developer Studio**), conectar ao ambiente alvo, clicar com botão direito em `<nome-da-aplicacao>.app` e selecionar **Compilar**.
3. **Compilar Fontes Backend:** Compilar no RPO os arquivos `.tlpp` (APIs) e `.prw` (MVC + fonte chamador `FwCallApp("<nome-da-aplicacao>")`).
4. **Configurar Menu (`SIGACFG`):** Para telas novas, acessar **Configurador (`SIGACFG`) > Ambiente > Cadastros > Menu**, incluir o item apontando para a função chamadora (ex.: `U_callMeuApp` ou `callMeusPets`) e salvar/atualizar o menu (`.xnu`).
5. **Validar Execução:** Abrir o **SmartClient** ou **WebApp**, acessar a rotina pelo menu configurado e validar carregamento do tema TOTVS, paginação (`FWAdapterBaseV2`) e chamadas REST.
