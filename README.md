# Portfólio React

Aplicação web responsiva (SPA) desenvolvida em React e TypeScript para apresentar minha trajetória na Engenharia da Computação, habilidades técnicas e projetos desenvolvidos, integrando consumo dinâmico de repositórios via API pública do GitHub e alternância de tema claro/escuro.

🔗 **Acesse o projeto online:** [Clique aqui para acessar o Deploy](https://SEU-LINK-DA-VERCEL-OU-NETLIFY.app)

---

## Prévia da Aplicação (Screenshots)

### Versão Desktop
![Preview Desktop](./docs/desktop.png)

### Versão Mobile
![Preview Mobile](./docs/mobile.png)

---

## Tecnologias Utilizadas

* **React 19 & TypeScript** – Construção de interfaces componentizadas e tipagem estática.
* **Vite** – Empacotador e servidor de desenvolvimento ultrarrápido.
* **Tailwind CSS** – Estilização utilitária, responsividade mobile-first e suporte a Dark Mode.
* **React Router DOM** – Roteamento SPA com `BrowserRouter`, `NavLink`, `Outlet` e rotas dinâmicas.
* **Context API & Hooks Customizados** – Gerenciamento global de tema (`ThemeContext`) com persistência no `localStorage` e consumo da **GitHub REST API**.

---

## Como Executar Localmente

1. **Clone o repositório:**
   ```bash
   git clone https://github.com
   ```
2. **Acesse a pasta do projeto:**
   ```bash
   cd SEU-REPOSITORIO
   ```
3. **Instale as dependências:**
   ```bash
   npm install
   ```
4. **Inicie o servidor de desenvolvimento:**
   ```bash
   npm run dev
   ```

---

## Reflexão – Impacto de Projetos Publicados e Documentados (Parte 4)

### Qual o impacto de ter um projeto documentado e publicado no seu portfólio como desenvolvedor?

Ter um projeto publicado online (deploy funcional) e bem documentado transforma o código de um simples exercício local em um **produto real e verificável**. Para quem avalia seu trabalho — sejam recrutadores, clientes ou outros desenvolvedores —, o link de produção comprova que você domina todo o ciclo de desenvolvimento: desde a escrita do código e integração com APIs até o build, configuração de rotas em servidor e entrega final sem erros.

### Por que o `README` é a primeira coisa que um recrutador lê?

O `README.md` funciona como a **vitrine e o cartão de visitas** de um repositório. Recrutadores e tech leads analisam dezenas de perfis diariamente e raramente têm tempo de clonar e instalar cada projeto manualmente logo no primeiro contato. Um `README` claro, com descrição objetiva, prints da interface (Desktop e Mobile), lista de tecnologias e o link direto para testar a aplicação online permite que o avaliador entenda o valor técnico do projeto em poucos segundos, demonstrando organização, comunicação clara e profissionalismo.
