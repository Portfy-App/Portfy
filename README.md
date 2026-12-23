<p align="center">
  <img src="assets/logo-portfy.png" alt="Logo do Portfy" width="140" />
</p>

<h1 align="center">Portfy</h1>

<p align="center">
  <strong>Planejamento financeiro pessoal, orçamento e simulação de investimentos em um só lugar.</strong>
</p>

<p align="center">
  <code>Em desenvolvimento ativo</code> · <code>.NET 10</code> · <code>ASP.NET Core</code> · <code>React 19</code> · <code>TypeScript</code> · <code>SQLite</code>
</p>

---

## Sobre o projeto

O **Portfy** é uma aplicação web de **gestão de orçamento pessoal e simulação de investimentos em carteira**: organiza receitas e despesas por categoria, permite montar e acompanhar uma carteira simulada de ativos, registrar aportes e visualizar relatórios e indicadores de mercado.

> **Importante:** o Portfy é uma ferramenta de **simulação e educação financeira**. Não movimenta dinheiro real, não custodia recursos e não constitui recomendação de investimento.

**Status:** protótipo funcional em evolução, em preparação para publicação em URL pública. O código-fonte é mantido no repositório privado **`Portfy-Core`** (acesso restrito à equipe de desenvolvimento); este repositório público apresenta o projeto, a arquitetura, a equipe e o roadmap.

## O que já funciona

- **Conta e sessão:** cadastro, login com JWT, atualização de perfil e salário, exclusão de conta.
- **Painel financeiro:** visão geral com salário, saldo disponível, patrimônio, total investido e renda disponível.
- **Orçamento por categoria:** criação, edição e remoção de categorias, lançamento de despesas e alerta de estouro de orçamento.
- **Investimentos (simulados):** catálogo de ativos (ações, FIIs, cripto, ETFs e renda fixa), compra e venda com preço médio ponderado, cadastro de novos ativos e cálculo de rendimento estimado por tipo de ativo.
- **Aportes:** registro de depósitos na carteira e histórico por período.
- **Relatórios:** consolidação financeira por período e exportação em CSV.
- **Mercado:** indicadores macroeconômicos do Banco Central e cotações/fundamentos via integrações externas.
- **Visual:** gráfico de orçamentos (ECharts), tema escuro com tokens de design próprios e ícones Lucide.

## Arquitetura

```mermaid
flowchart LR
    U["Navegador (usuário)"] -->|HTTPS| SPA["SPA React 19 + TypeScript<br/>Vite · Tailwind CSS · ECharts"]
    SPA -->|"JSON + JWT (Authorization: Bearer)"| API["API ASP.NET Core 10"]
    API --> DB[("SQLite<br/>EF Core + migrations")]
    API --> MERCADO["Integrações de mercado<br/>BRAPI · FMP · Banco Central/SGS"]
```

| Camada | Tecnologia |
|---|---|
| **Backend** | ASP.NET Core 10 (Web API) · EF Core + SQLite · JWT Bearer · BCrypt · FluentValidation · rate limiting |
| **Frontend** | React 19 · TypeScript · Vite 8 · Tailwind CSS 4 · ECharts · lucide-react · axios |
| **Testes** | xUnit — **247 testes** automatizados (domínio, serviços, persistência, API, integrações e middleware) |
| **Processo** | ADRs e documentação de arquitetura/funcionalidades · design tokens e prototipagem antes do código (Penpot) · estudos de LGPD e conformidade |

### Destaques de engenharia

- **Segurança:** autenticação JWT com chave obrigatória via variável de ambiente, senhas em BCrypt (fator 12), rate limiting por IP (login, cadastro e mercado) e respostas de erro padronizadas em `ProblemDetails`.
- **Domínio rico:** `Ativo` abstrato com cinco subclasses e rendimento polimórfico; invariantes de carteira (compra limitada ao saldo, venda limitada à posição, preço médio ponderado) e ciclo de vida com estados `Ativa` / `Suspensa` / `Encerrada`.
- **Persistência:** SQLite com migrations versionadas, seed idempotente e isolamento dos dados por usuário (posse por `UsuarioId`).
- **Qualidade:** 247 testes automatizados; validação de entrada com FluentValidation; build limpo (0 erros e 0 avisos).
- **Frontend:** camada de serviços centralizada com interceptors (token, erros, sessão expirada), tokens de design no Tailwind e gráficos ECharts.

## Equipe e contribuições

### Equipe atual

| Integrante | Principais contribuições |
|---|---|
| **Carlos Florenzano** | Arquitetura e documentação técnica (ADRs, arquitetura, inventário de funcionalidades), API de cadastro (FluentValidation e BCrypt), integração com SQLite, organização do repositório e README, estudos de design e conformidade (LGPD) e preparação do deploy. |
| **Lucas Gomes** | API de finanças e integrações de mercado (BRAPI, FMP e Banco Central), implementação do SQLite e da posse de dados por usuário, sistema de login. |
| **Sérgio Lucas Gomes** | Frontend (layout, dashboard, barra lateral, categorias, relatórios por período, mostrar/ocultar senha), base do SQLite e polimorfismo de ativos, correções da avaliação AV2, revisão e integração de branches. |
| **Miguel Martins** | Modelo de domínio `CarteiraSimulada` e higiene do repositório (`.gitignore`, remoção de arquivos de build do rastreio). |

> As frentes acima refletem as principais contribuições registradas no histórico do projeto; todos os integrantes participam da evolução, revisão e validação do produto.

### Antigos contribuidores

| Integrante | Contribuição em etapa anterior |
|---|---|
| **Arthur Salonikio** | Criação da classe de domínio `Usuario`, base da identidade e do controle de acesso. |
| **Karina Braga Louzada** | Criação da classe de domínio `AporteSimulado`, base dos aportes na carteira. |

> Contribuíram em etapas anteriores do projeto (setembro de 2026) e não integram a equipe atual.

## Status e próximos passos

| Frente | Situação |
|---|---|
| Aplicação web pública (URL + HTTPS) | em preparação |
| Recuperação de senha e verificação de conta por e-mail | planejado |
| Autenticação em dois fatores (TOTP) | planejado |
| CI (build, testes e lint) e Dockerfile | planejado |
| Tela de venda de ativos e simulador de rendimento | planejado |
| Open Finance somente leitura via parceiro autorizado | estudado; previsto para futuro mais distante (fora do MVP) |

## Acesso e contato

- **Aplicação Web:** *em breve*
- **Suporte e dúvidas:** suporteportfy@gmail.com

---

© 2026 Portfy. Todos os direitos reservados.
