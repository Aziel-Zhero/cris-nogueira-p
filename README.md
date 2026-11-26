# Cris Nogueira — Landing Page Horizontal

Landing page de página única com rolagem lateral (LP horizontal), estética editorial sertaneja em tons de marrom e bege, superfícies em *glassmorphism*, menu transparente com equalizador animado no hover e modal dinâmico de ingressos.

## Visão Geral da Arquitetura

* **Stack:** HTML5, Tailwind CSS (via CDN com configuração customizada) e JavaScript puro (*vanilla JS*).
* **Navegação Horizontal (`#horizontal-track`):** Converte o movimento vertical da roda do mouse (`wheel`) e setas do teclado (`ArrowLeft` / `ArrowRight`) em rolagem horizontal interpolada via `requestAnimationFrame` no desktop, mantendo toque horizontal (`snap-x`) no mobile.
* **Barras de Rolagem Ocultas:** Regras em CSS (`scrollbar-width: none`, `-ms-overflow-style: none` e `::-webkit-scrollbar { display: none }`) mantêm a navegação fluida sem exibir barras de rolagem.
* **Menu Transparente com Equalizador (`nav.nav-jump`):** Menu sem fundo ou borda e sem player de áudio, exibindo os títulos das seções (`Início`, `Sobre`, `Eventos`, `Redes`) com animação de barras equalizadoras no *hover* (e no estado ativo no mobile).
* **Camada Atmosférica (`60fps`):** *Blobs* difusos, linhas curvas em SVG e textura de grão em camada fixa com deslocamento por `transform: translate3d()`.
* **Modal de Ingressos (`#ticket-modal`):** Abre ao clicar em **Garantir Ingresso** nos cards da agenda e preenche título, data/hora, local, lote, valor e link externo via atributos `data-*`.

## Estrutura de Arquivos

```text
.
├── index.html
└── img/
    ├── cris-nogueira-hero.jpeg
    └── cris-nogueira-sobre.png