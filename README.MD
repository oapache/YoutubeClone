# 🎬 YouTube 

Um clone da interface do YouTube desenvolvido com HTML e CSS puro, focando em **design responsivo** e  **boas práticas de desenvolvimento web** .

## 📸 Preview

### Desktop

* Layout de duas colunas com vídeo principal e relacionados
* Navbar responsiva com busca centralizada
* Seção de interações (like, share, subscribe)

### Mobile

* Layout adaptativo que empilha verticalmente
* Menu hamburger para navegação
* Otimizado para touch devices

## 🚀 Tecnologias Utilizadas

* **HTML5** - Estrutura semântica
* **CSS3** - Estilização e responsividade
* **Flexbox** - Layout moderno e flexível
* **Media Queries** - Responsividade para diferentes telas

## 🎯 Funcionalidades

### ✅ Implementadas

* [X] Navbar responsiva
* [X] Player de vídeo principal
* [X] Informações do canal (avatar, nome, inscritos)
* [X] Botões de interação (curtir, compartilhar, download)
* [X] Descrição do vídeo
* [X] Seção de vídeos relacionados
* [X] Design responsivo (desktop, tablet, mobile)
* [X] Hover effects nos botões

## 📱 Responsividade

<pre class="font-ui border-border-100/50 overflow-x-scroll w-full rounded border-[0.5px] shadow-[0_2px_12px_hsl(var(--always-black)/5%)]"><table class="bg-bg-100 min-w-full border-separate border-spacing-0 text-sm leading-[1.88888] whitespace-normal"><thead class="border-b-border-100/50 border-b-[0.5px] text-left"><tr class="[tbody>&]:odd:bg-bg-500/10"><th class="text-text-000 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] px-2 [&:not(:first-child)]:border-l-[0.5px]">Dispositivo</th><th class="text-text-000 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] px-2 [&:not(:first-child)]:border-l-[0.5px]">Breakpoint</th><th class="text-text-000 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] px-2 [&:not(:first-child)]:border-l-[0.5px]">Layout</th></tr></thead><tbody><tr class="[tbody>&]:odd:bg-bg-500/10"><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">Desktop</td><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">> 1024px</td><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">Duas colunas lado a lado</td></tr><tr class="[tbody>&]:odd:bg-bg-500/10"><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">Tablet</td><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">768px - 1024px</td><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">Duas colunas adaptadas</td></tr><tr class="[tbody>&]:odd:bg-bg-500/10"><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">Mobile</td><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">< 768px</td><td class="border-t-border-100/50 [&:not(:first-child)]:-x-[hsla(var(--border-100) / 0.5)] border-t-[0.5px] px-2 [&:not(:first-child)]:border-l-[0.5px]">Coluna única empilhada</td></tr></tbody></table></pre>

## 🛠️ caso queira clonar

```bash
git clone https://github.com/oapache/youtube-clone.git
```

## 📁 Estrutura do Projeto

```
youtube-clone/
│
├── index.html                 # Página principal
├── assets/
│   ├── css/
│   │   └── global.css        # Estilos globais
│   └── img/
│       ├── logo-youtube.svg
│       ├── dio-img.svg
│       ├── dio-circle.svg
│       ├── video1.svg
│       └── ... (outros ícones)
└── README.md
```

## 🎨 Design System

### Cores

* **Primary** : `<span class="inline-block w-3 h-3 border-[0.5px] border-border-200 rounded flex-shrink-0 shadow-sm mr-1 align-middle"></span>#FF0000` (Vermelho YouTube)
* **Background** : `<span class="inline-block w-3 h-3 border-[0.5px] border-border-200 rounded flex-shrink-0 shadow-sm mr-1 align-middle"></span>#F9F9F9` (Cinza claro)
* **Text** : `<span class="inline-block w-3 h-3 border-[0.5px] border-border-200 rounded flex-shrink-0 shadow-sm mr-1 align-middle"></span>#333333` (Cinza escuro)
* **Secondary** : `<span class="inline-block w-3 h-3 border-[0.5px] border-border-200 rounded flex-shrink-0 shadow-sm mr-1 align-middle"></span>#666666` (Cinza médio)

### Tipografia

* **Font Family** : 'Roboto', sans-serif
* **Base Size** : 10px (através de font-size: 62.5%)
* **Scale** : rem units para responsividade

### Spacing

* **Base Unit** : 1rem = 10px
* **Small** : 0.5rem - 1rem
* **Medium** : 1.5rem - 2rem
* **Large** : 3rem - 4rem

## 🔧 Principais Desafios Resolvidos

### Layout Responsivo

* **Problema** : Width fixo que não se adaptava
* **Solução** : Flexbox com proporções dinâmicas (flex: 2 e flex: 1)

### Posicionamento

* **Problema** : `position: absolute` causando overflow
* **Solução** : Layout baseado em flexbox e grid
