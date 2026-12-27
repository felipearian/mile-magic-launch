# Landing page do Curso de Milhas (Método Emissão Inteligente)

Página de vendas do curso de milhas para iniciantes da Rubia Lemos. Uma página única, em português, com contador de oferta, seções de argumento, depoimentos e FAQ. Todos os botões de compra levam para o produto na Hotmart.

![Topo da página com o contador de oferta, o título e o botão de compra](docs/images/hero.png)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-12-0055FF?logo=framer&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-testes-6E9F18?logo=vitest&logoColor=white)

> Prints tirados rodando o projeto localmente (`npm run dev`).

## Seções da página

Na ordem em que aparecem (`src/pages/Index.tsx`):

1. **Contador de oferta**: 24 horas a partir da primeira visita. O fim fica salvo no `localStorage` (`cmi-countdown-end`), então recarregar a página não zera o relógio.
2. **Hero**: título, subtítulo, botão "QUERO COMEÇAR AGORA", preço (12x de R$ 20,37 ou R$ 197 à vista) e garantia de 7 dias. Ícones de viagem flutuando no fundo e borda animada na foto.
3. **Para quem é o curso**: quatro cards com o perfil de quem deve comprar.
4. **O que você vai aprender**: cinco tópicos do curso.
5. **Depoimentos**: prints de alunos rodando em faixa contínua (marquee).
6. **Feedback em vídeo**: vídeo de aluno servido de `public/`.
7. **Quem é Rubia Lemos**: apresentação da professora.
8. **Por que escolher este curso**: acesso imediato, estudo no próprio ritmo, garantia e parcelamento.
9. **Perguntas frequentes**: acordeão com quatro perguntas.
10. **Chamada final** com o botão de compra e rodapé.

## Telas

| Para quem é | O que você vai aprender |
| --- | --- |
| ![Quatro cards com o perfil do aluno](docs/images/para-quem.png) | ![Lista dos cinco tópicos do curso](docs/images/o-que-aprende.png) |

| Por que escolher | Perguntas frequentes |
| --- | --- |
| ![Benefícios: acesso imediato, ritmo próprio, garantia e preço](docs/images/beneficios.png) | ![FAQ em acordeão](docs/images/faq.png) |

<p align="center">
  <img src="docs/images/mobile.png" alt="Topo da página no celular" width="300">
</p>

## Stack

- React 18 + TypeScript + Vite
- Tailwind CSS, componentes shadcn/ui (Radix) e alguns componentes Magic UI (`blur-in`, `border-beam`, `shine-border`)
- Framer Motion para as animações de entrada e os ícones flutuantes
- Vitest + Testing Library (há um teste de exemplo em `src/test/`)

## Estrutura

```
src/
  pages/Index.tsx           monta as seções na ordem
  components/
    CountdownTimer.tsx      contador de 24h
    HeroSection.tsx         topo e link da Hotmart
    ForWhoSection.tsx
    WhatYouLearnSection.tsx
    TestimonialsSection.tsx prints de alunos em marquee
    FeedbackVideoSection.tsx
    AboutSection.tsx
    BenefitsSection.tsx
    FAQSection.tsx
    FinalCTASection.tsx
    magicui/                efeitos visuais
  assets/                   foto da Rubia e prints de depoimento
public/                     vídeo de depoimento, imagens e favicon
```

O link de compra está repetido em `HeroSection.tsx` e `FinalCTASection.tsx` (`HOTMART_LINK`). Para trocar o produto, altere os dois.

## Rodando localmente

Precisa de Node 18 ou mais novo.

```bash
npm install
npm run dev
```

Abre em `http://localhost:8080`. Não há variáveis de ambiente.

| Comando | O que faz |
| --- | --- |
| `npm run build` | gera o site estático em `dist/` |
| `npm run preview` | serve o build localmente |
| `npm run test` | roda os testes com Vitest |
| `npm run lint` | roda o ESLint |

## Deploy

Não há deploy cadastrado no repositório. Como é um site estático, qualquer host de estáticos serve (Vercel, Netlify, Cloudflare Pages) com build `npm run build` e saída `dist`.

## Pendências

- `index.html` ainda usa a imagem de compartilhamento padrão do Lovable em `og:image` e `twitter:image`. Vale trocar por uma imagem do curso para o link ficar bonito no WhatsApp e nas redes.
