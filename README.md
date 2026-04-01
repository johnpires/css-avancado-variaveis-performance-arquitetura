# CSS Avançado: Variáveis, Performance e Arquitetura

Projeto do curso **CSS Avançado: Variáveis, Performance e Arquitetura** da plataforma [DestinoDev](https://destinodev.com).

## Sobre o Curso

Domine os conceitos mais avançados do CSS moderno e eleve a qualidade dos seus projetos web. Este curso abrange:

- **Custom Properties e Design Tokens**: Variáveis CSS, tokens semânticos e sistemas de design escaláveis
- **Performance e Otimização**: Repaint, reflow, aceleração GPU e otimização de seletores
- **Arquitetura CSS**: BEM, ITCSS, SMACSS e organização em projetos de grande escala
- **CSS Moderno**: Container Queries, Houdini, CSS Cascade Layers e novas features
- **CSS-in-JS e Preprocessadores**: Sass, PostCSS, Styled Components, Lightning CSS
- **Projeto Final**: Design System completo com tokens, componentes e suporte a tema escuro

## Estrutura do Projeto

```
css-avancado-variaveis-performance-arquitetura/
├── design-system/          # Projeto Final - Design System Completo
│   ├── tokens/             # Tokens de design (cores, tipografia, espaçamento)
│   ├── base/               # Reset e estilos globais
│   ├── components/         # Componentes UI (Button, Input, Badge, Card, Modal)
│   ├── layouts/            # Grid e Container
│   ├── themes/             # Temas claro e escuro
│   ├── utilities/          # Classes utilitárias
│   └── index.css           # Ponto de entrada
├── exemplos/               # Exemplos práticos de cada módulo
│   ├── custom-properties/  # Módulo 1: Custom Properties e Design Tokens
│   ├── performance/        # Módulo 2: Performance e Otimização
│   ├── arquitetura/        # Módulo 3: Arquitetura CSS
│   ├── css-moderno/        # Módulo 4: CSS Moderno
│   └── preprocessadores/   # Módulo 5: CSS-in-JS e Preprocessadores
└── README.md
```

## Módulos

### Módulo 1: Custom Properties e Design Tokens
- Variáveis CSS vs pré-processadores
- Tokens semânticos e primitivos
- Temas dinâmicos com Custom Properties
- Design Tokens em escala: do Figma ao código
- Animações com Custom Properties
- Houdini: @property e Paint API
- Custom Properties para lógica CSS avançada

### Módulo 2: Performance e Otimização CSS
- Entendendo o Critical Rendering Path
- Seletores eficientes e complexidade CSS
- Repaint vs Reflow
- will-change e content-visibility
- CSS e Web Vitals
- Estratégias de carregamento de CSS
- Ferramentas de profiling e análise

### Módulo 3: Arquitetura CSS
- BEM: fundamentos e boas práticas
- ITCSS: escalando CSS em equipes
- CSS Modules e escopo local
- Cascade Layers: @layer
- Utility-first CSS
- Migrando projetos legados

### Módulo 4: CSS Moderno
- Container Queries
- :has() e seletores avançados
- CSS Grid Subgrid
- Cascade Layers avançado
- CSS Nesting nativo
- color-mix() e relative colors
- @scope e isolamento

### Módulo 5: CSS-in-JS, Preprocessadores e Ferramentas
- Sass/SCSS avançado
- PostCSS: transformando CSS
- CSS-in-JS com Styled Components e Emotion
- Lightning CSS e build pipelines
- Testes de CSS e Visual Regression
- Storybook para documentação

### Módulo 6: Projeto Final - Design System Completo
- Planejamento: tokens e estrutura
- Sistema de grid e layout
- Componentes base: Button, Input, Badge
- Tema escuro e temas dinâmicos
- Animações e micro-interações
- Documentação e publicação

## Como Usar

1. Clone o repositório
2. Abra os arquivos de exemplo em seu editor
3. Explore cada módulo seguindo o curso
4. Implemente o design system no projeto final

## Tecnologias

- CSS puro (Custom Properties, Grid, Container Queries)
- Sass/SCSS
- PostCSS
- Lightning CSS
- Styled Components (exemplos React)

## Licença

Este projeto é para fins educacionais. Veja [DestinoDev](https://destinodev.com) para mais cursos.
