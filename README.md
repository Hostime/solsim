# ☀️ SolSim — Simulador de Economia Solar

![Stack](https://img.shields.io/badge/Stack-JavaScript%20%7C%20HTML%20%7C%20CSS-0F172A?style=flat-square)
![Tipo](https://img.shields.io/badge/Tipo-Simulador%20%2B%20Captação%20de%20Leads-16A34A?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

🔗 **Demo ao vivo:** [hostime.github.io/solsim](https://hostime.github.io/solsim/)  
📰 **Contexto:** desenvolvido para o portal [Casas Com Verde](https://casascomverde.com.br) (nicho de energia solar e casas sustentáveis)

---

## 🎯 O que é

Simulador interativo que calcula em tempo real o potencial de economia com energia solar fotovoltaica, considerando parâmetros regionalizados dos 27 estados brasileiros e a legislação vigente (Lei 14.300/2022 - Fio B).

O projeto une **ferramenta educativa** + **máquina de captação de leads qualificados** para integradores solares parceiros.

## ✨ Funcionalidades

### Simulador Público
- Cálculo instantâneo de potência do sistema (kWp), número de painéis, investimento, payback e economia em 25 anos
- **27 estados calibrados** com tarifa média e irradiação solar regional
- Controles ao vivo: conta de luz, tipo de telhado, cobertura desejada, potência do módulo, inflação energética
- **3 gráficos interativos** em SVG puro (sem bibliotecas):
  - Custo acumulado rede vs. solar em 25 anos
  - Geração mensal com sazonalidade
  - Composição do investimento (donut chart)
- Projeção de CO₂ evitado e equivalência em árvores plantadas
- Exportação do estudo em HTML para download
- Compartilhamento direto via WhatsApp

### Captação de Leads
- Formulário com validação completa (nome, WhatsApp, cidade)
- **Consentimento LGPD explícito** com checkbox obrigatório
- Honeypot anti-bot
- Dados enviados ao painel administrativo

### Painel Administrativo
- Visão geral: total de leads, taxa de conversão, ticket médio
- Gráfico de captações nos últimos 14 dias
- Filtros avançados por estado, status e período
- Gestão completa de leads (editar, alterar status, excluir)
- Exportação de leads em CSV

## 🏗️ Arquitetura

**v1 (atual):** aplicação front-end autocontida em um único `index.html`
- HTML5 semântico + CSS3 (variáveis customizadas, grid, flexbox)
- JavaScript vanilla (ES6+): cálculos, DOM, localStorage, gráficos SVG
- Zero dependências externas, zero build tools
- Deploy simples: GitHub Pages ou qualquer servidor estático

**v2 (roadmap):** API REST em PHP + MySQL
- Backend em PHP 8 com PDO e prepared statements
- Banco MySQL para persistência real de leads
- Autenticação por token para endpoints protegidos
- Stack já validada no projeto [mapa-linguagens](https://github.com/Hostime/mapa-linguagens)

## 🔧 Parâmetros Configuráveis

| Parâmetro | Padrão | Descrição |
|-----------|--------|-----------|
| Custo por kWp | R$ 4.500 | Valor turn-key médio de mercado |
| Eficiência Lei 14.300 | 82% | Considera Fio B gradual |
| Taxa mínima | R$ 55/mês | Disponibilidade da distribuidora |
| Inflação energética | 5,5%/ano | Média histórica conservadora |
| Degradação painéis | 0,5%/ano | Garantia de performance |

Todos editáveis via painel admin ou no código (`DEF_PARAMS`).

## 🚀 Como rodar

**Opção 1 — Abrir direto:**
