# 🎨 Sunner S3D — Modelador 3D Web

O **Sunner S3D** é um modelador 3D experimental que roda no navegador, sem instalação. A versão pública atual é a **v58**, distribuída em um único arquivo HTML: [`sunner-s3d-v58.html`](sunner-s3d-v58.html).

> ⚠️ **Status experimental:** o projeto está em desenvolvimento ativo. Para trabalho importante, salve/exporte o projeto com frequência e considere o Blender como ferramenta principal até uma versão estável.

## 🚀 Como abrir

### Pela web

Abra o arquivo [`index.html`](index.html) em uma hospedagem estática (por exemplo, GitHub Pages). Ele redireciona para a versão atual do modelador.

### No computador ou celular

1. Baixe [`sunner-s3d-v58.html`](sunner-s3d-v58.html).
2. Abra o arquivo em um navegador moderno (Chrome, Edge, Firefox, Brave ou navegador mobile).
3. Aguarde o carregamento das bibliotecas e comece a modelar.

> O aplicativo é distribuído em um único HTML, mas ainda carrega Three.js, Cannon.js e o exportador GLB via CDN. Por isso, a primeira abertura precisa de internet.

## ✨ Principais recursos

- **Viewport 3D interativa** com Three.js, câmera orbital, grade, iluminação e sombras.
- **Perfis de desempenho:** Automático, Compatibilidade, Médio e Alto.
- **Hierarquia de cena (Outliner)** para organizar, selecionar, ocultar e renomear objetos.
- **Transformações** de mover, rotacionar e escalar nos eixos X, Y e Z, com gizmos e multisseleção.
- **Primitivas:** cubo, esfera, icosfera, cilindro, cone, toro, plano, cápsula e nó toroidal.
- **Materiais PBR:** cor, rugosidade, metalicidade e estilos de shader.
- **Texturas procedurais:** 16 texturas geradas por código, sem baixar imagens externas.
- **Fluidos e física:** transformação de objetos em líquido, modos oceano/caixa/cachoeira e controles de viscosidade, vento e congelamento.
- **Animação:** linha do tempo com keyframes de posição, rotação e escala.
- **Assistente de IA:** geração de cenas por texto com provedores compatíveis configurados pelo usuário.
- **Persistência e exportação:** autosave no navegador, projeto em JSON e exportação para formatos como GLB, OBJ e PNG.

## 📚 Documentação

- [`READMEV2.txt`](READMEV2.txt) — manual técnico detalhado. Ele menciona a V59, que ainda não é a versão pública deste repositório; use a v58 como referência do arquivo atual.
- [`Fluidos3DABRIRAQUI.txt`](Fluidos3DABRIRAQUI.txt) — resumo do sistema de fluidos e física.
- [`texturasproceduaisABRIRAQUI.txt`](texturasproceduaisABRIRAQUI.txt) — resumo das texturas procedurais.

## 🛠️ Tecnologias

- HTML5 e CSS3
- JavaScript
- Three.js (WebGL)
- Cannon.js (física)

## 📌 Status do projeto

🚧 **Em desenvolvimento ativo (v58).** Novas ferramentas, correções e melhorias de compatibilidade estão sendo adicionadas continuamente.
