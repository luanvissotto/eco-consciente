# 🌳 EcoConsciente | Pelo Nosso Futuro

O **EcoConsciente** é uma plataforma web interativa voltada à conscientização ambiental de forma visual, moderna e dinâmica. Desenvolvido como um projeto acadêmico, o site aborda temas cruciais da crise climática global e traz ferramentas práticas para que os usuários possam calcular e mitigar seus impactos individuais no planeta.

---

## 🚀 Funcionalidades Principais

### 1. Crise Climática & Aquecimento Global
* **Mecânica do Efeito Estufa:** Gráfico interativo explicativo demonstrando a retenção de calor por gases poluentes na atmosfera.
* **Acordo de Paris:** Dados-chave do tratado climático global de 2015 (COP21) e a importância do limite de 1.5°C.
* **Consequências Globais:** Resumo visual do impacto do aquecimento, como elevação do nível do mar, eventos climáticos extremos e acidificação dos oceanos.

### 2. O Caso Brasil (Nossos Biomas)
* **Amazônia:** Carrossel dinâmico e gráficos interativos sobre as taxas de desmatamento baseadas em dados do INPE (PRODES).
* **Cerrado:** Destaque sobre a "floresta invertida" e a supressão de vegetação devido à expansão agrícola.
* **Pantanal:** Abordagem sobre as queimadas recorrentes e secas históricas que ameaçam a maior planície alagável do mundo.

### 3. A Força da Reciclagem
* **Economia Circular:** Comparativo visual intuitivo entre o modelo de consumo linear (extrair-produzir-descartar) e o circular.
* **Os 5 R's da Sustentabilidade:** Diagrama dinâmico e interativo apresentando os pilares: *Repensar, Recusar, Reduzir, Reutilizar e Reciclar*.
* **Mitigação:** Orientações sobre a redução do consumo de plásticos, combate aos microplásticos e a prática da compostagem doméstica.

### 4. Ferramentas Práticas de Cálculo
* **Calculadora de Pegada de Carbono:** Estima a emissão anual de CO2e do usuário com base no tipo de transporte semanal, alimentação e consumo elétrico doméstico.
* **Calculadora de Consumo de Água:** Avalia o gasto diário e semanal do usuário através de sliders interativos (banho, torneiras, descarga e lavagem de roupas) com base em dados de referência da SABESP e da ANA.

---

## 🛠️ Tecnologias Utilizadas

O projeto foi construído do zero priorizando performance, responsividade e uma identidade visual moderna (estilo Dark Mode / Glassmorphism):

* **Estrutura:** HTML5 Semântico.
* **Estilização:** CSS3 Moderno (Vanilla CSS), utilizando variáveis (CSS Variables), gradientes refinados, transições e micro-animações.
* **Interatividade e Lógica:** JavaScript Vanilla (ES6+).
* **Gráficos:** [Chart.js](https://www.chartjs.org/) (carregado via CDN).
* **Tipografia:** Google Fonts (fontes *Inter*, *Outfit* e *Space Grotesk*).
* **Ícones:** [Bootstrap Icons](https://icons.getbootstrap.com/).

---

## 📁 Estrutura de Arquivos

```text
projeto-ecoconsciente/
├── index.html                  # Página principal e única do projeto
├── README.md                   # Documentação do projeto
├── assets/                     # Pasta de recursos estáticos
│   ├── css/
│   │   └── styles.css          # Estilos globais, temas e animações
│   ├── js/
│   │   ├── interacoes.js       # Comportamento dinâmico (carrosséis, menu, etc.)
│   │   ├── calculadoras.js     # Lógica das calculadoras de Carbono e Água
│   │   └── graficos.js         # Configuração e renderização dos gráficos com Chart.js
│   ├── media/
│   │   └── fundo-terra.mp4     # Vídeo de fundo da seção Hero
│   └── img/                    # Imagens ilustrativas organizadas por biomas/temas
```

---

## 💻 Como Executar o Projeto

Como o projeto é totalmente baseado em tecnologias front-end estáticas, você pode executá-lo de duas formas simples:

### Opção 1: Direto no Navegador (Simples)
1. Baixe ou clone o repositório.
2. Dê um duplo clique no arquivo `index.html` para abri-lo no seu navegador web de preferência.

### Opção 2: Servidor Local (Recomendado)
Para uma experiência melhor (garantindo o funcionamento correto do carregamento de vídeos e scripts locais), utilize um servidor de desenvolvimento simples:
* **VS Code:** Instale a extensão **Live Server** e clique em "Go Live".
* **Python:** Execute no terminal da pasta do projeto:
  ```bash
  python -m http.server 8000
  ```
  E acesse `http://localhost:8000` no seu navegador.

---

## 👥 Equipe de Desenvolvimento
O projeto conta com uma área dedicada para apresentar todos os colaboradores responsáveis pela idealização, design e desenvolvimento da plataforma.
