# Skill Claude Code: TOTVS Protheus (AdvPL/TLPP) + Angular PO-UI

Skill modular para o **Claude Code** voltada ao desenvolvimento full-stack no ecossistema **TOTVS Protheus**, cobrindo backend **AdvPL / TLPP** (APIs REST e dicionário de dados) e frontend **Angular + PO-UI** integrado nativamente ao ERP.

## Propósito

Padronizar e acelerar a criação, manutenção e deploy de soluções Protheus com interface web moderna (PO-UI), garantindo aderência às diretrizes oficiais do **TDN TOTVS** e evitando retrabalho entre backend, frontend e empacotamento no RPO.

## Principais Recursos Cobertos

- **Backend TLPP & AdvPL:** Namespaces, tipagem forte, JSON nativo (`JsonObject`), tratamento de exceções (`TRY / CATCH / ENDTRY`), anotações REST (`@Get`, `@Post`, `@Put`, `@Delete`), objeto `oRest`, persistência MVC (`FWLoadModel`) e preservação de encoding `Windows-1252`.
- **APIs REST com `FWAdapterBaseV2`:** Arquitetura em 3 camadas (`Controller -> Service -> Data`) com suporte padrão a paginação (`page`, `pageSize`), ordenação (`sort`), seleção de campos (`fields`) e filtros OData (`filter`).
- **Consultas ao Dicionário de Dados (`SX2` / `SX3` / `SIX`) e Funções AdvPL:** Padrões de nomenclatura Protheus (`FWxFilial`, `RetSqlName`, `TamSX3`, `D_E_L_E_T_ = ' '`) e estratégia de busca pontual em bases offline sem estourar o contexto de tokens.
- **Tema TOTVS (`@totvs/po-theme`):** Configuração e ordem obrigatória de carregamento CSS no `angular.json` (`variables -> theme -> core`) e uso exclusivo de tokens CSS do tema (sem valores hard-coded).
- **Integração `@totvs/protheus-lib-core`:** Configuração de `ProtheusLibCoreModule`, `src/assets/data/appConfig.json`, `ProAppConfigService` (`loadAppConfig()`, `insideProtheus()`, `callAppClose()`), `ProJsToAdvplService` (JS <-> AdvPL) e roteamento inicial (`index.html`) para `TWebEngine`.
- **Empacotamento `.app` e Deploy (`FwCallApp`):** Automação de build (`ng build` + `.zip` renomeado para `.app`), compilação no RPO via VS Code (TOTVS Developer Studio), chamada `FwCallApp("<nome>")` sem extensão e cadastro no menu do `SIGACFG`.
- **Protocolo de Entrega Sem Pontas Soltas:** Regra obrigatória no `SKILL.md` que garante que toda criação ou alteração de tela, rotina ou API termine com um resumo da **Etapa Atual** e um checklist exato dos **Próximos Passos para Rodar no Protheus**.

## Estrutura de Arquivos

```text
.claude/
└── skills/
    └── totvs-protheus-poui/
        ├── SKILL.md                               # Instruções principais e protocolo de entrega
        └── references/
            ├── advpl-tlpp-e-dicionario.md         # TLPP, FWAdapterBaseV2, FwCallApp e SX2/SX3/SIX
            └── angular-poui-e-libcore.md          # PO-UI, @totvs/po-theme, lib-core e build .app
```

> Os arquivos em `references/` são carregados sob demanda pelo Claude Code apenas quando a tarefa exigir detalhes específicos de backend ou frontend.

## Como Instalar e Usar

### Opção 1: Instalação por Projeto (Recomendado para Equipes)
Copie a pasta `.claude/skills/totvs-protheus-poui/` para dentro do diretório `.claude/skills/` na raiz do seu projeto:

```bash
# Exemplo via git clone temporário (Linux/macOS/Git Bash)
git clone https://github.com/<seu-usuario>/totvs-protheus-poui-skill.git /tmp/totvs-skill
mkdir -p .claude/skills
cp -r /tmp/totvs-skill/.claude/skills/totvs-protheus-poui .claude/skills/
```

```powershell
# Exemplo no Windows PowerShell (a partir da raiz do seu projeto)
git clone https://github.com/<seu-usuario>/totvs-protheus-poui-skill.git "$env:TEMP\totvs-skill"
New-Item -ItemType Directory -Force -Path ".claude\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\totvs-skill\.claude\skills\totvs-protheus-poui" ".claude\skills\"
```

### Opção 2: Instalação Global (Disponível em Todos os Projetos)
Copie a pasta `totvs-protheus-poui/` para o diretório global de skills do Claude Code:

- **Linux / macOS:** `~/.claude/skills/totvs-protheus-poui/`
- **Windows (PowerShell):**
  ```powershell
  New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\skills" | Out-Null
  Copy-Item -Recurse -Force ".claude\skills\totvs-protheus-poui" "$env:USERPROFILE\.claude\skills\"
  ```

## Exemplos de Prompts para Acionar a Skill

- *"Crie uma API REST em TLPP usando FWAdapterBaseV2 para listar e manter clientes da tabela SA1 com paginação e filtro OData."*
- *"Crie uma tela Angular com PO-UI usando @totvs/po-theme para cadastro de pedidos, consumindo a API /api/v1/pedidos e preparada para rodar via FwCallApp."*
- *"Configure o @totvs/protheus-lib-core neste projeto Angular com appConfig.json, botão de sair usando ProAppConfigService e script automatizado para gerar o arquivo .app."*
- *"Consulte os campos obrigatórios e índices da tabela SB1 no dicionário SX3/SIX e gere o AddMapFields correspondente em TLPP."*
- *"Crie a função AdvPL chamadora com FwCallApp para abrir meu app empacotado e me passe o checklist completo para cadastrar no SIGACFG."*
