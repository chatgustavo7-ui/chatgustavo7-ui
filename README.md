<p align="center">
  <img src="assets/banner.svg" alt="Gustavo Vitória de Camargo — fundador da KRYPTA, full-stack, IA e automação" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gustavo-vitoria-de-camargo-0922a6427"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://gvcgroup.xyz"><img src="https://img.shields.io/badge/GVCgroup.xyz-071A2D?style=for-the-badge&logo=googlechrome&logoColor=00E5FF" alt="Portfólio e currículo"></a>
  <a href="https://krypta.online"><img src="https://img.shields.io/badge/krypta.online-071A2D?style=for-the-badge&logo=googlechrome&logoColor=00E5FF" alt="KRYPTA"></a>
  <a href="https://github.com/K-VERTICE"><img src="https://img.shields.io/badge/K--VERTICE-071A2D?style=for-the-badge&logo=github&logoColor=00E5FF" alt="K-VERTICE"></a>
</p>

# Gustavo Vitória de Camargo

Fundador da **KRYPTA** e desenvolvedor full-stack em Cascavel/PR, trabalhando remoto.

Construo software e automação prática para operações enxutas — hoje com foco em agências e equipes de social media: **briefing → copy → criativo → aprovação registrada → relatório**, com agentes de IA sob aprovação humana para gasto, publicação e envio.

Vim da engenharia civil: estagiei em obra, aprovações de projeto e automação/inovação, e foi automatizando o trabalho dos colegas que virei desenvolvedor. Curso Engenharia de Software e coloco sistema em produção de ponta a ponta — modelo de dados, backend, interface, servidor, HTTPS, backup e monitoramento.

## Aberto a oportunidades

Busco vaga remota de **desenvolvedor full-stack com foco em IA/automação** ou **suporte técnico SaaS/hosting** (Linux, DNS, domínios, e-mail, APIs), sem deixar de operar a KRYPTA. Inglês: leitura fluente e escrita para chat/e-mail; conversa funcional. Portfólio/currículo: [gvcgroup.xyz](https://gvcgroup.xyz) · [CV em PDF](https://gvcgroup.xyz/Gustavo-Vitoria-de-Camargo-CV.pdf).

## Projeto em destaque

### [krypta-barber](https://github.com/chatgustavo7-ui/krypta-barber) — SaaS multi-tenant para barbearias
Agenda, ficha de clientes, agendamento online com sinal por Pix, relatórios e PWA instalável. No ar em [barber.krypta.online](https://barber.krypta.online).

- **Isolamento de verdade:** um banco só, com Row-Level Security do PostgreSQL — consulta sem filtro devolve zero linhas, não dado de outra barbearia.
- **Pagamento marketplace:** o barbeiro conecta a própria conta (OAuth Mercado Pago) e recebe direto nela.
- **Testado em navegador real:** agendamento online até a agenda, PWA offline e pagamentos.

`Next.js` `TypeScript` `PostgreSQL + RLS` `Prisma` `Mercado Pago` `PWA`

### [nf-erp-matcher](https://github.com/chatgustavo7-ui/nf-erp-matcher) — validação de NF contra ERP
Casa itens de nota fiscal com o cadastro do ERP. Uma trava determinística de medidas (`16MM`, `35KV`) roda antes da similaridade de texto, para não casar itens de bitola diferente. Demo pública da técnica; o sistema de cliente é privado.

`Python` `automação` `text-matching` `ERP`

### VagaViva — agenda clínica sem buraco (MVP)
Confirmação/remarcação por WhatsApp, lista de espera que recupera vaga cancelada, fila única da secretária, retornos e checklist anti-glosa. Piloto assistido de 14 dias em validação.

### Precifica Autônomo — precificação offline
PWA para gráfica, confeitaria, estética, marmita e designer: custo, tempo, margem, taxa, preço sugerido e por unidade, salvo localmente.

## Operação KRYPTA (privado)

| Frente | O que é |
|---|---|
| Painéis de operação | 12 espaços de operação/vendas alimentados por Data Bridge somente leitura |
| Agent Bridge | Agentes (Claude/Codex/Antigravity) em VPS própria, papéis definidos, gate humano para gasto/publicação/envio |
| Tracking honesto | Clique ≠ venda aprovada; corte de teste por venda aprovada, não por impressão |
| Motion design | Criativos animados com benchmark de concorrente e QA de movimento |

Código de cliente e de operação fica privado; mostro mais numa conversa técnica.

## Stack

`TypeScript` `React` `Next.js` `Node.js` `Python` `PostgreSQL` `Prisma` `C#/.NET` `Rust/Tauri` `Docker` `Linux` `nginx`

Claude Code e agentes de IA fazem parte do meu fluxo de engenharia, com revisão humana antes de produção.
