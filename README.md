# Carlos-CGS | Portfólio

Portfólio de **Carlos Garcia (Carlos-CGS)**, desenvolvedor Full Stack. Reúne projetos, jogos,
cursos e certificações, além do CodeVerse, minha série de artigos e projetos educativos.

**Site:** https://carlos-cgs.github.io/

## Páginas

| Página | O que tem |
| --- | --- |
| [Home](https://carlos-cgs.github.io/) | Apresentação, sobre mim, tecnologias, jogos e projetos com vídeos de demonstração |
| [CodeVerse](https://carlos-cgs.github.io/codeverse.html) | CodeVerse.edu (jogos educativos gratuitos para crianças do 1º ao 6º ano), CodeVerse Python 2025 e CodeVerse 2026 |
| [Cursos e Certificações](https://carlos-cgs.github.io/cursos.html) | Badges, bootcamps e lista de cursos com filtros por nome, ano, tipo e linguagem |
| Jogos | [Memória Tech](https://carlos-cgs.github.io/games/MemoriaTech-Game/), [Galinha Feliz](https://carlos-cgs.github.io/games/GalinhaFeliz-Game/), [Genius Game](https://carlos-cgs.github.io/games/GeniusGame/) e [Número Secreto](https://carlos-cgs.github.io/games/JogoNumeroSecreto/) |

## Destaques

- Tema claro e escuro, com a escolha salva no navegador
- Layout responsivo, pensado para celular, tablet e desktop
- Animações de entrada e de rolagem que respeitam a opção de reduzir movimento do sistema
- Acessibilidade: navegação por teclado, foco visível, textos alternativos e contraste conferido
- SEO: metadados Open Graph, dados estruturados (JSON-LD), `sitemap.xml` e `robots.txt`

## Tecnologias

- HTML, CSS e JavaScript, sem framework e sem etapa de build
- [GSAP](https://gsap.com/) + ScrollTrigger: abertura da capa e efeito de profundidade na rolagem
- [AOS](https://michalsnik.github.io/aos/): seções aparecendo ao rolar a página
- [Prism](https://prismjs.com/): destaque de código Python no CodeVerse
- Fontes Barlow e Cinzel (Google Fonts)

As bibliotecas são carregadas por CDN; o site continua legível se alguma delas não carregar.

## Estrutura

```
├── index.html            Página inicial
├── codeverse.html        CodeVerse
├── cursos.html           Cursos e certificações
├── 404.html              Página de endereço não encontrado
├── assets/
│   ├── css/styles.css    Estilos do site (temas claro e escuro)
│   ├── javascript/       Scripts gerais e dados do CodeVerse e dos cursos
│   └── images/           Imagens, ícones e capas dos vídeos
├── videos/               Demonstrações dos projetos
├── games/                Os quatro jogos, cada um na sua pasta
├── sitemap.xml
└── robots.txt
```

## Rodar localmente

Como não há build, basta servir a pasta do projeto. Por exemplo, com a extensão
**Live Server** do VS Code (botão *Go Live*), ou pelo terminal:

```bash
python -m http.server 5500
```

Depois abra http://localhost:5500.

## Publicação

O site é publicado pelo **GitHub Pages** a partir da branch `main` deste repositório
(`Carlos-CGS.github.io`). Cada push na `main` atualiza o site em alguns minutos.

## Contato

- LinkedIn: [carlos-cgs](https://www.linkedin.com/in/carlos-cgs/)
- GitHub: [Carlos-CGS](https://github.com/Carlos-CGS)
- E-mail: garcia.mar.mil@gmail.com

## Licença

O **código** está sob a licença [MIT](LICENSE): pode ser estudado, copiado e adaptado.

As **fotos** de Carlos Garcia, a **identidade visual pessoal** (logotipo do leão e cartão
holográfico com o nome) e as **imagens do CodeVerse.edu** (logotipo, personagens e telas do
aplicativo) **não** fazem parte da licença MIT: todos os direitos reservados, sem uso permitido
fora deste site sem autorização. Os detalhes e a lista de arquivos estão em
[LICENSE](LICENSE). Logotipos de terceiros pertencem aos respectivos donos.
