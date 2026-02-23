# Newsletter

- Projeto de uma página de inscrição de newsletter usando Tailwind CSS via CDN.
- Inclui temas personalizados (cores e fonte), animações e comportamento responsivo.

## Visão Geral

- Página principal: formulário de inscrição com título, descrição e botão.
- Responsivo: layout em colunas no desktop e em coluna única no mobile.
- Interações: animações ao passar o mouse (desktop) e ao tocar (mobile).

## Páginas

- Newsletter: [newsletter.html](file:///c:/Users/DELL/Desktop/Alura%20-%20Next.js%20%26%20TailwindCSS/Alura%20-%20NewsLetter/Alura%20-%20newsletter/newsletter.html)
- Portfolio simples: [indexGabriela.html](file:///c:/Users/DELL/Desktop/Alura%20-%20Next.js%20%26%20TailwindCSS/Alura%20-%20NewsLetter/Alura%20-%20newsletter/indexGabriela.html)
- Imagens esperadas: `image/icone-mergulhador.svg`

## Tecnologias

- Tailwind CSS via CDN
- HTML5

## Tema e Configuração do Tailwind

- A configuração é feita inline no `<head>` usando `tailwind.config`.
- Paleta de cores:
  - `azul.claro`: `#C5DFFF`
  - `azul.escuro`: `#061E3C`
  - `azul.hover`: `#1057B0`
- Fonte:
  - `inter`: `['Inter', 'sans-serif']`
- Animações:
  - Keyframes `sino_kf` com rotação
  - `animation.sino`: `sino_kf 0.31s ease-in-out infinite`

Exemplo (trecho de [newsletter.html](file:///c:/Users/DELL/Desktop/Alura%20-%20Next.js%20%26%20TailwindCSS/Alura%20-%20NewsLetter/Alura%20-%20newsletter/newsletter.html#L9-L36)):

```html
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: { azul: { claro: '#C5DFFF', escuro: '#061E3C', hover: '#1057B0' } },
        fontFamily: { inter: ['Inter', 'sans-serif'] },
        keyframes: {
          sino_kf: { '0%, 100%': { transform: 'rotate(-10deg)' }, '50%': { transform: 'rotate(10deg)' } }
        },
        animation: { sino: 'sino_kf 0.31s ease-in-out infinite' }
      }
    }
  }
</script>
```

## Responsividade e Layout

- `body` centraliza o conteúdo com `items-center` e `justify-center`.
- `main` define o container com `flex` e padding.
- No desktop (`lg:`), usa duas colunas: imagem à esquerda e card à direita (`lg:w-1/2` cada).
- No mobile, apenas o card fica visível.

Exemplo de seções (trecho de [newsletter.html](file:///c:/Users/DELL/Desktop/Alura%20-%20Next.js%20%26%20TailwindCSS/Alura%20-%20NewsLetter/Alura%20-%20newsletter/newsletter.html#L39-L48)):

```html
<body class="bg-azul-claro font-inter flex justify-center items-center h-screen">
  <main class="flex px-6 drop-shadow-2xl lg:w-3/4">
    <section class="bg-azul-escuro hidden lg:block w-1/2 rounded-l-none">
      <img class="p-6 m-auto" src="image/icone-mergulhador.svg" alt="icone de mergulhador">
    </section>
    <section class="bg-white p-10 gap-6 flex flex-col lg:w-1/2 justify-center lg:rounded-l-none">
      ...
    </section>
  </main>
</body>
```

## Interações e Animações

- Usa `group` no container e `group-hover`/`group-active` nos ícones para animar:
  - `group-hover:animate-ping` para o ping do ícone pequeno (desktop)
  - `group-active:animate-ping` para toque no mobile
  - `group-hover:animate-sino` e `group-active:animate-sino` para o sino principal

Trecho (ver [newsletter.html](file:///c:/Users/DELL/Desktop/Alura%20-%20Next.js%20%26%20TailwindCSS/Alura%20-%20NewsLetter/Alura%20-%20newsletter/newsletter.html#L49-L64)):

```html
<div class="self-center relative group cursor-pointer">
  <svg class="fill-azul-escuro absolute top-0 left-1 opacity-0 group-hover:opacity-100 group-hover:animate-ping group-active:animate-ping" ...></svg>
  <svg class="w-12 h-12 fill-azul-claro stroke-azul-escuro group-hover:animate-sino group-active:animate-sino" ...></svg>
</div>
```

## Como Executar

- Método simples: abrir `newsletter.html` diretamente no navegador (duplo clique).
- Alternativas:
  - Extensão “Live Server” do editor para hot-reload.
  - Servidor estático local (por exemplo, `python -m http.server`) e acessar `http://localhost:8000/`.

## Personalização

- Cores: ajustar o objeto `colors.azul` dentro de `tailwind.config`.
- Fonte: alterar `fontFamily.inter` e garantir que a fonte esteja carregada.
- Animações: editar `keyframes.sino_kf` e `animation.sino`.

## Próximos Passos

- Integrar submissão do formulário (ex.: fetch para uma API).
- Validar e exibir mensagens de erro/sucesso.
- Adicionar testes de acessibilidade (labels, contraste, foco).

