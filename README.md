📚 Enciclopédia FRINGE — Recriando o Wikipedia com Layout Moderno

Projeto desenvolvido como parte do Desafio de Projeto – HTML Módulo 2 (DIO), com o objetivo de recriar uma página estilo Wikipedia, porém com layout moderno, estrutura semântica, recursos multimídia, acessibilidade, tabelas informativas e navegação intuitiva.

Este projeto utiliza como tema a série FRINGE, trazendo personagens, curiosidades, temporadas, audiência e outros conteúdos em um formato limpo, responsivo e acessível.

🧠 Objetivos do Projeto

✔ Reproduzir estrutura semelhante ao Wikipedia

✔ Usar HTML5 semântico corretamente

✔ Criar layout moderno com CSS3

✔ Implementar acessibilidade (NVDA + WAVE)

✔ Inserir imagens, tabelas, vídeos, links internos e externos

✔ Layout em três colunas (menu lateral + conteúdo + âncoras)

✔ Criar experiência visual inspirada em Sci-Fi / FRINGE

🖥 Tecnologias Utilizadas

HTML5 semântico

CSS3 (Flexbox + Grid)

Google Fonts (Audiowide)

Responsividade (Mobile-first)

Acessibilidade (ARIA, alt-text, headings, contraste)

YouTube embeds

Tabela moderna estilizada

Animações personalizadas


♿ Acessibilidade

Este projeto foi desenvolvido com foco em acessibilidade, incluindo:

Uso correto de header, nav, main, section, article, aside, footer

Atributos alt em todas as imagens

Uso de aria-label para navegação

Estrutura de títulos coerente (h1 → h2 → h3…)

Contraste adequado (testado no WAVE)

Fácil navegação usando teclado

Compatível com leitores de tela como NVDA

📂 Estrutura do Projeto
```
/
├── index.html
├── README.md
└── assets/
     ├── css/
     │    └── style.css
     ├── images/
          └── (todas as imagens utilizadas no site)
```

📑 Recursos Inseridos
🔹 Menu lateral (esquerdo)

Links para todas as seções do conteúdo.

🔹 Conteúdo central

Inclui:

Sinopse

Personagens

Elenco

Temporadas (tabela resumida)

Produtores

Audiência

Observadores (lado a lado com imagem)

Universo Alternativo

Curiosidades

🔹 Aside (direita)

Atalhos rápidos para navegação direta.

🔹 Tabelas Modernas

Design minimalista sci-fi em:

Personagens

Elenco

Temporadas

Produtores

🔹 Animações

Fade-in

Zoom suave em imagens

Glow nos títulos estilo FRINGE

Efeito sci-fi no menu lateral

🔹 Cursor Personalizado

Estilo FRINGE com brilho azul neon.


🚀 Como Executar o Projeto

Faça o clone:

git clone https://github.com/SEU-USUARIO/fringe-wikipedia.git


Abra o arquivo:

index.html


Não é necessário servidor. Basta abrir no navegador.

📈 Otimizações realizadas

Layout responsivo

Melhoria de contraste

Otimização para Lighthouse (performance + acessibilidade)

Compressão e renomeação de imagens

Uso de preconnect e fontes otimizadas

Cursor reduzido (24x24 px, fundo transparente)

🧪 Testes Recomendados

NVDA → leitura correta das seções

WAVE → validação de contraste, alt-text e estrutura

Lighthouse → acessibilidade acima de 90

Teste mobile (Chrome DevTools)

👨‍💻 Autor

Mark Frank
Projeto acadêmico desenvolvido para a DIO

📜 Licença

Este projeto é de uso educacional e não possui vínculo com a série FRINGE ou seus autores originais.