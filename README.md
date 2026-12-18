# solsim
# ☀️ SolSim — Simulador de Economia Solar & Captação de Leads

![Status](https://img.shields.io/badge/Status-v1%20front--end-16A34A?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS%20vanilla-0F172A?style=flat-square)
![Zero deps](https://img.shields.io/badge/depend%C3%AAncias-zero-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

🔗 **Demo ao vivo:** [hostime.github.io/solsim](https://hostime.github.io/solsim/)
📰 **Contexto:** criado para o portal [Casas Com Verde](https://casascomverde.com.br)
(nicho de energia solar e casas sustentáveis).

---

## 🎯 O que é e por que construí

Artigos sobre energia solar geram tráfego, mas convertem pouco sem uma resposta
personalizada. O SolSim resolve isso: o visitante simula a economia **na hora,
sem cadastro**, e só depois decide deixar o contato para receber o estudo
completo — aplicando reciprocidade (resultado antes do formulário) para
aumentar a conversão.

## ✨ Funcionalidades

**Simulador público**
- Cálculo em tempo real: potência (kWp), nº de módulos, investimento,
  economia mensal, payback e economia líquida em 25 anos
- **Parâmetros dos 27 estados** (tarifa R$/kWh e geração kWh/kWp·mês)
- Controles ao vivo: conta de luz, UF, tipo de telhado, cobertura desejada,
  potência do módulo, inflação energética e degradação dos painéis
- **3 gráficos em SVG puro** (sem bibliotecas): rede vs. solar em 25 anos com
  tooltip e marcador de payback, geração mês a mês e composição do investimento
- Impacto ambiental: CO₂ evitado/ano e equivalência em árvores
- Exportação do estudo em `.html` e envio por WhatsApp com resumo pré-preenchido
- Captação de leads com **consentimento LGPD explícito**, máscara de telefone,
  validação e honeypot anti-bot

**Painel administrativo (demo)**
- Visão geral: total de leads, novos, taxa de conversão, ticket médio,
  funil e gráfico de captações dos últimos 14 dias
- Gestão de leads: busca, filtros por UF/status, ordenação, visões salvas,
  seleção em lote, drawer de detalhe com edição e **excluir com desfazer**
- Exportação **CSV** (compatível com Excel BR)
- **Parâmetros editáveis ao vivo**: custo por kWp, eficiência da Lei 14.300,
  taxa mínima, fator de CO₂, WhatsApp de destino e calibração por estado

**Qualidade**
- Arquivo único, **zero dependências**, sem build
- Tema dia/noite, layout responsivo, `prefers-reduced-motion`,
  navegação por teclado e `aria-live` nos resultados

## 🏗️ Arquitetura

**v1 (atual):** aplicação front-end autocontida em um único `index.html`
(HTML + CSS + JavaScript vanilla). Persistência em `localStorage`, com 10 leads
de demonstração pré-carregados — ideal para validar a interface e o fluxo de
conversão sem servidor.

**v2 (roadmap):** API REST em **PHP 8 + MySQL** (PDO, prepared statements) para
persistir leads no servidor, autenticação real e painel multiusuário. Esse
stack já está implementado no meu projeto
[mapa-linguagens](https://github.com/Hostime/mapa-linguagens).

## 🚀 Como rodar

Por ser front-end puro, basta **abrir o `index.html` no navegador**.
Ou servir localmente:

    php -S localhost:8000

- Simulador: `http://localhost:8000`
- Painel admin: botão **Painel** no topo · senha demo **`solar2026`**

## 🔎 Transparência técnica

Tarifas, irradiação e custo por kWp são **estimativas médias editáveis** no
painel. O cálculo aplica a **Lei 14.300/2022** (cobrança gradual do Fio B) e a
taxa mínima de disponibilidade — por isso a economia fica em torno de 88% da
fatura, e **a conta não zera**. Os resultados são orientação inicial e não
substituem estudo técnico presencial.

## 🗺️ Roadmap

- [x] v1: simulador + gráficos SVG + captação de leads + painel admin (localStorage)
- [ ] v1.1: integração ViaCEP (cidade/UF automáticas pelo CEP)
- [ ] v2: API REST PHP + MySQL, autenticação real e persistência no servidor
- [ ] v3: reescrita do front em React (Vite) consumindo a mesma API
- [ ] v3.1: testes unitários da camada de cálculo (Vitest)

## 🧠 Aprendizados

- Separar **lógica de cálculo** da **interface** permitiu testar as contas
  isoladamente e prepara a migração para React sem reescrever regras de negócio
- Gráficos em **SVG puro**: controle total de tema, tooltips e performance,
  sem dependências externas
- **CRO aplicado ao código**: mostrar o resultado antes de pedir o contato
  reduz o abandono do formulário
- Modelagem de um CRUD completo com filtros, ordenação, seleção em lote e
  desfazer — mesmo antes de existir back-end

## 👨‍💻 Autor

**Ederson Hostim** — Desenvolvedor Web em formação (JavaScript, PHP, MySQL),
com background em SEO técnico, CRO e Marketing Digital.
🌐 [casascomverde.com.br](https://casascomverde.com.br) · 🐙 [GitHub](https://github.com/Hostime)
