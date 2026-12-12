# Portfólio React – Entrega Parcial do Projeto Final

Aplicação SPA desenvolvida com **React**, **TypeScript**, **Vite**, **React Router DOM**, **Context API** (`ThemeContext` com persistência no `localStorage`) e **Tailwind CSS**, conectada à API pública do GitHub.

## Escopo e Estrutura de Pastas (Parte 1)

* `src/components/`: Componentes visuais reutilizáveis (`Button`, `Card`, `Nav`, `Footer`, `Layout`).
* `src/pages/`: Páginas conectadas ao roteador (`Home`, `Projects`, `ProjectDetail`, `Skills`).
* `src/services/`: Camada de comunicação com APIs externas (`api.ts`).
* `src/contexts/`: Gerenciamento de estado global com Context API (`ThemeContext.tsx`).
* `src/hooks/`: Hooks customizados para consumo de contexto e dados (`useTheme.ts`, `useGitHubRepositories.ts`).

## Como executar

1. Clone o repositório
2. Instale as dependências: `npm install`
3. Inicie o servidor: `npm run dev`
---

## Prévia da Aplicação (Screenshots)
**Home/Inicio: Apresentação**
<img width="1910" height="987" alt="image" src="https://github.com/user-attachments/assets/13375c21-9bb4-48e1-8f2e-cbaad6c08de9" />
<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/485e32e6-6500-4b80-915f-a0394bf13d29" />
**Home/Inicio: Projetos em Destaque**
<img width="1915" height="757" alt="image" src="https://github.com/user-attachments/assets/66ef5a41-d1f8-488c-94c4-ab582043530e" />
<img width="1917" height="762" alt="image" src="https://github.com/user-attachments/assets/0ca88c84-e188-4260-8176-80ec35ebb231" />
**Home/Inicio: Sobre**
<img width="1917" height="777" alt="image" src="https://github.com/user-attachments/assets/1753a58c-7723-4fbc-bdca-fc72f62bf305" />
<img width="1917" height="782" alt="image" src="https://github.com/user-attachments/assets/ee999e82-45b2-4f24-a214-e8c947d933a4" />
**Home/Inicio: Contato**
<img width="1917" height="982" alt="image" src="https://github.com/user-attachments/assets/4b442034-7e45-4127-be50-74fdde4e5db6" />
<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/f8ce7ed0-192e-4562-b583-fd9977ae199f" />

**Projetos: Projetos Concluidos**
<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/b3843215-ae83-4c25-b404-b57a4c5b1b60" />
<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/e616fdc2-d287-4c03-b42b-42c13c6b22a8" />

**Projetos: Mural do Github**
<img width="1917" height="987" alt="image" src="https://github.com/user-attachments/assets/1663255f-c584-44d9-8661-fa702dd88618" />
<img width="1917" height="986" alt="image" src="https://github.com/user-attachments/assets/afd0c535-8c49-45a8-bf2b-4a3628997c4c" />

**Habiliades e Tecnologias: Habilidade e Proficiência**
<img width="1917" height="982" alt="image" src="https://github.com/user-attachments/assets/eec11f2a-7e62-4da5-90c7-ce36de9158e6" />
<img width="1917" height="990" alt="image" src="https://github.com/user-attachments/assets/0d80cd7e-259b-4046-81d2-7032e2f40dd6" />
**Habiliades e Tecnologias: Aprendendo e Explorando**
<img width="1917" height="585" alt="image" src="https://github.com/user-attachments/assets/a287445c-5567-405e-bc41-21edcea453fa" />
<img width="1917" height="582" alt="image" src="https://github.com/user-attachments/assets/22c0dd79-29fa-46c7-affe-786ac72e0bee" />


**Habiliades e Tecnologias: Formação, Atividade e Interesses**
<img width="1857" height="892" alt="image" src="https://github.com/user-attachments/assets/bb2f3768-f941-4302-9ff1-7d46354f3ccc" />
<img width="1862" height="892" alt="image" src="https://github.com/user-attachments/assets/09a279cf-31ac-4ea7-8880-16e55247883b" />


## Tecnologias Utilizadas

* **React e TypeScript** – Construção de interfaces componentizadas e tipagem estática.
* **Vite** – Empacotador e servidor de desenvolvimento ultrarrápido.
* **Tailwind CSS** – Estilização utilitária, responsividade mobile-first e suporte a Dark Mode.
* **React Router DOM** – Roteamento SPA com `BrowserRouter`, `NavLink`, `Outlet` e rotas dinâmicas.
* **Context API e Hooks Customizados** – Gerenciamento global de tema (`ThemeContext`) com persistência no `localStorage` e consumo da **GitHub REST API**.

---

## Reflexão – Separação de Responsabilidades no React (Parte 4)

### Qual a importância de separar as páginas (`pages`) dos componentes reutilizáveis (`components`) e da lógica de API (`services`) em um projeto React que está crescendo?

Separar a aplicação em camadas bem definidas aplica o princípio da **Separação de Responsabilidades (SoC)** e traz ganhos essenciais conforme o sistema cresce:

1. **Manutenibilidade e localização rápida de bugs:** Quando cada pasta tem um papel claro, fica imediato saber onde alterar um layout de tela (`pages`), um botão (`components`) ou uma requisição HTTP (`services`), sem precisar vasculhar arquivos gigantes.
2. **Reutilização real de código:** Componentes visuais como `Button` e `Card` ficam desacoplados das regras de negócio, podendo ser reaproveitados em qualquer página sem duplicação. Da mesma forma, funções em `services/` podem ser chamadas por múltiplas telas.
3. **Escalabilidade e trabalho em equipe:** Diferentes desenvolvedores conseguem trabalhar simultaneamente na interface, nas rotas e na integração com o back-end sem gerar conflitos constantes nos mesmos arquivos, além de facilitar testes unitários isolados.

