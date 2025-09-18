
# PROMPT MESTRE DE DESENVOLVIMENTO: Nexus Prompt

## 1. Visão Geral e Arquitetura

O objetivo é construir o **Nexus Prompt**, uma aplicação web elegante e interativa projetada para ajudar fundadores de startups e desenvolvedores a transformar suas ideias de aplicativos em prompts de desenvolvimento detalhados e prontos para serem usados por IAs. O aplicativo guia o usuário através de um formulário inteligente de 11 passos, fazendo perguntas estratégicas sobre a função, público, design e funcionalidades do app. Ao longo do processo, o usuário pode solicitar sugestões geradas por IA para refinar suas ideias. Ao final, o sistema consolida todas as respostas em um "prompt mestre" abrangente, que pode ser entregue a uma IA de desenvolvimento (como Gemini ou ChatGPT) para construir um protótipo funcional.

A arquitetura será baseada em **Next.js** com **TypeScript** para o frontend e utilizará **Firebase Authentication** para o gerenciamento de usuários (login/cadastro com E-mail e Senha). O design será **mobile-first**, moderno e escuro, utilizando **Tailwind CSS** e componentes **ShadCN**. A interatividade e as animações serão aprimoradas com **Framer Motion**, e o backend de IA será alimentado por **Genkit**.

## 2. Página de Login e Cadastro

A entrada do aplicativo deve ser profissional e cativante.

*   **Layout:** Uma tela de login centralizada sobre um fundo animado.
*   **Fundo:** Utilize a biblioteca `tsparticles` para criar um fundo de partículas roxas e azuis que se movem lentamente e interagem com o cursor do mouse, criando um efeito de "nébula digital".
*   **Formulário:** Um card de vidro (backdrop-blur) com bordas suaves e um brilho sutil da cor primária. O formulário deve conter:
    *   Um logotipo animado no topo.
    *   Campos para "E-mail" e "Senha".
    *   Um botão "ACESSAR" proeminente.
    *   Um link "Ainda não tem conta? Cadastre-se" que leva à página de cadastro.
*   **Página de Cadastro:** Semelhante à de login, mas com campos para "Nome", "E-mail", "Confirmar E-mail" e "Senha".
*   **Autenticação:** A lógica de `signIn` e `signUp` deve ser gerenciada pelo Firebase Authentication, com tratamento de erros (ex: "E-mail já em uso", "Senha incorreta") exibidos através de "toasts" (notificações flutuantes).
*   **Rodapé:** Incluir um rodapé discreto com os créditos dos desenvolvedores.

## 3. Layout Principal (Dashboard)

Após o login, o usuário entra no layout principal, que consiste em uma interface de duas colunas.

*   **Sidebar (Menu Lateral):** Uma barra lateral à esquerda, colapsável (recolhe para mostrar apenas ícones). Deve conter os seguintes itens de menu, com ícones e tooltips:
    *   **Criar Prompt:** (Ícone: `BotMessageSquare`) Leva à ferramenta de criação de prompt.
    *   **Meus Prompts:** (Ícone: `Home`) Uma página placeholder que no futuro listará os prompts salvos.
    *   **Configurações:** (Ícone: `Settings`) Uma página para o usuário editar seu nome.
    *   **Sair:** (Ícone: `LogOut`) Encerra a sessão do usuário e o redireciona para a página de login.
*   **Área de Conteúdo Principal:** O espaço à direita onde as páginas selecionadas no menu serão renderizadas.

## 4. Páginas de Funcionalidade (O Coração do App)

### 4.1. Página "Criar Prompt" (`BuilderPage.tsx`)

Esta é a funcionalidade central. Ela consiste em um formulário de 11 passos contido em um único componente.

*   **Estrutura:** Um card central que exibe um passo de cada vez.
*   **Navegação:** Botões "Avançar" e "Voltar" para navegar entre os passos. Um indicador de progresso (pontos) na parte inferior mostra a etapa atual. A validação de campos é obrigatória antes de avançar.
*   **Passos do Formulário:**
    1.  **Função Principal:** Um `Textarea` para o usuário descrever o que o app faz.
    2.  **Nome do Projeto:** Um `Input` para o nome do app. Deve ter um botão "Sugerir com IA" (`Wand2`) que chama uma flow Genkit (`generateNameSuggestions`) para gerar e exibir nomes e suas explicações, que podem ser clicados para preencher o campo.
    3.  **Propósito (Antes e Depois):** `Textarea` para a transformação que o app proporciona. Botão de sugestão de IA.
    4.  **Público-Alvo:** `Textarea` para descrever os usuários.
    5.  **Peça Central:** `Textarea` para definir a unidade de dados principal do app. Botão de sugestão de IA.
    6.  **Momento Mágico:** `Textarea` para o "momento uau" da UX. Botão de sugestão de IA.
    7.  **Menu Principal:** `Textarea` para listar os itens de navegação. Botão de sugestão de IA.
    8.  **Recursos Adicionais:** `Textarea` para outras funcionalidades.
    9.  **Nível de Personalização:** `RadioGroup` com opções "Padrão" vs. "Personalizada".
    10. **Identidade Visual:** Um passo agrupado com seletores para "Estilo Visual" (cards interativos), "Cores Principais" (`Input`), e "Fonte" (`RadioGroup`).
    11. **Funcionalidades Complementares:** Uma tela que exibe uma lista de `Checkbox` com sugestões de funcionalidades geradas por IA (`generateFeatureSuggestions`). O usuário pode selecionar as que desejar.

*   **Botão Final:** Ao final dos 11 passos, um botão "Gerar Prompt" (`Sparkles`) é exibido. Ao ser clicado, ele envia todos os dados do formulário para a flow Genkit `generateAppPrompt`.

### 4.2. Página de Resultado (`ResultPage.tsx`)

*   **Layout:** Após a geração, esta página é exibida. Ela mostra um título "Seu Prompt está Pronto!" e um `Textarea` grande, não editável, contendo o prompt mestre gerado.
*   **Ações:**
    *   Botão "Copiar Prompt" (`Copy`) para copiar o texto para a área de transferência.
    *   Botão "Criar Novo Prompt" (`RefreshCw`) para resetar o formulário.
    *   Botão "Próximos Passos" (`Rocket`) que leva à página de instruções.

### 4.3. Página de Instruções (`InstructionsPage.tsx`)

*   **Conteúdo:** Uma página com um título e uma grade de cards. Cada card representa uma ferramenta de IA recomendada (Firebase Studio, Gemini, ChatGPT, etc.) onde o prompt pode ser utilizado. Os cards contêm o logo, uma breve descrição e botões de ação ("Copiar Prompt" e "Abrir Ferramenta").

## 5. Diretrizes de Design e Componentes

*   **Paleta de Cores:** Tema escuro. Background: `#0c0a1a`. Primário: Roxo vibrante (`#A06CD5`). Accents: Azul claro (`#6CB4D5`). Texto: branco e tons de cinza claro.
*   **Tipografia:** Fonte `Space Grotesk` para títulos e `Inter` para corpo de texto.
*   **Componentes (ShadCN):** Estilizar `Card`, `Button`, `Input`, `Textarea`, `Checkbox`, `RadioGroup` para combinar com a identidade visual. Botões devem ter animação de "hover" e "click" com `framer-motion`. Os componentes devem ter bordas arredondadas (`--radius: 24px`) e sombras suaves para dar profundidade.
*   **Animações:** Use `framer-motion` para transições de página suaves (fade-in/slide-in) e para microinterações nos botões e cards, tornando a experiência fluida e moderna.
