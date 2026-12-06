# Projeto Zoom

Recriação estática, em HTML e CSS, da página inicial do site do Zoom, feita como exercício de layout. Não tem relação oficial com a empresa; é um projeto de estudo.

## O que a página contém

- Cabeçalho com logo, menu (Produtos, Soluções, Recursos, Planos e preços) e botões "Entrar em contato" e "Inscreva-se"
- Seção de destaque sobre o IA Companion e imagem de capa
- Seção de organizações, com imagem e texto
- Rodapé com chamadas para registro e planos

Os links são provisórios (apontam para `#`).

## Estrutura

```text
.
├── index.html     # Página única
├── css/style.css  # Estilos
└── img/           # Logo (SVG), capa e imagem de organizações
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5 e CSS3.
