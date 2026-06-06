# ⚛️ Exercícios React + Vite

Este é um repositório dedicado ao aprendizado, prática e fixação dos conceitos fundamentais da biblioteca **React**, utilizando o **Vite** como ferramenta de construção (build tool) de última geração para um ambiente de desenvolvimento ultra-rápido.

O objetivo deste projeto é construir uma base sólida no desenvolvimento front-end moderno, organizando exercícios práticos que vão desde a manipulação de estados até a componentização avançada.

---

## 🛠️ Tecnologias Utilizadas e Suas Funções

Abaixo estão detalhadas as tecnologias configuradas no ecossistema deste projeto:

### 1. React (v18.2.0)
* **O que é:** Uma biblioteca JavaScript de código aberto focada na construção de interfaces de usuário baseadas em componentes.
* **Função no Projeto:** Gerenciar a interface de forma declarativa. Em vez de manipular o DOM manualmente com JavaScript puro, o React permite dividir a aplicação em blocos de códigos reutilizáveis e independentes (**Componentes**), otimizando a performance e a renderização da tela.

### 2. Vite (v5.1.4)
* **O que é:** Um *bundler* e ferramenta de build front-end extremamente leve e veloz.
* **Função no Projeto:** Gerenciar o servidor de desenvolvimento local. Ele substitui ferramentas legadas com vantagens cruciais:
  * **Inicialização Instantânea:** Inicia o servidor local quase imediatamente.
  * **Hot Module Replacement (HMR):** Atualiza no navegador apenas o módulo modificado em milissegundos após salvar o código, preservando o estado da aplicação durante os testes.

### 3. @vitejs/plugin-react (v4.2.1)
* **O que é:** O plugin oficial de integração entre o ecossistema Vite e o React.
* **Função no Projeto:** Habilitar o suporte ao compilador Babel para transformar os arquivos `.jsx` (sintaxe que mistura HTML e JavaScript) em código JavaScript nativo e legível para qualquer navegador web, além de injetar o suporte ao *Fast Refresh*.

### 4. HTML5 e Módulos ES (ECMAScript Modules)
* **O que é:** A estrutura de marcação web padrão associada ao sistema moderno de módulos do JavaScript.
* **Função no Projeto:** O arquivo `index.html` atua como ponto de entrada único, utilizando o carregamento de scripts via `type="module"`. Isso permite que o navegador realize o carregamento assíncrono e nativo dos arquivos que usam comandos como `import` e `export`.

---

## 🚀 Como Executar o Projeto Localmente

Siga os passos abaixo para clonar o repositório e rodar a aplicação na sua máquina:

### Pré-requisitos
Antes de começar, você vai precisar ter instalado em sua máquina:
* [Git](https://git-scm.com/)
* [Node.js](https://nodejs.org/) (Recomendado versão LTS)

### Passo a Passo

**1. Clone este repositório:**
```bash
git clone [https://github.com/SEU-USUARIO/exercicios-react.git](https://github.com/SEU-USUARIO/exercicios-react.git)
