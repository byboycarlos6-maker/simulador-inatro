# Simulador de Exames INATRO - Módulo 2

Uma aplicação web mobile-first de alto desempenho que simula o exame teórico de condução do INATRO. O projeto conta com design premium (Cyber-Tech), áudio de alta qualidade e métricas rigorosas de performance e conversão.

## 🚀 Funcionalidades
- **Interface Cyber-Tech**: Design moderno com glassmorphism e cores dinâmicas.
- **Mobile-First**: Otimizado para 100% de responsividade (flexbox, clamp, tap-targets).
- **Áudio Adaptativo**: Sistema avançado que contorna bloqueios de autoplay no iOS Safari e Android Chrome, oferecendo locuções contínuas durante o simulado.
- **Single Page Application (SPA)**: Navegação ultra-rápida via JavaScript vanilla sem refresh de página.
- **UX Premium**: Animações CSS suaves, loader realista e transições de página sem travamentos.

## 🛠️ Tecnologias Utilizadas
- **HTML5 & CSS3** (Vanilla)
- **JavaScript ES6+**
- Vídeos com suporte `async` da API da Wistia.

## 📦 Como rodar o projeto localmente
Como este é um projeto focado no lado do cliente (Client-side), não há dependências de build pesadas.
1. Clone o repositório.
2. Utilize uma extensão como **Live Server** (VS Code) para abrir o arquivo `index.html`.
3. Navegue até o endereço gerado (geralmente `http://127.0.0.1:5500/index.html`).

## 🌐 Deploy (Vercel)
O projeto está configurado e pronto para deploy automático pela Vercel. 
As regras de rotas puras e headers de segurança estão configuradas no arquivo `vercel.json`.

1. Importe o projeto do GitHub na dashboard da Vercel.
2. A configuração não requer comandos de build especiais para o frontend estático.
3. Clique em **Deploy**.

## 📝 Controle de Variáveis Sensíveis (.env)
A aplicação consome serviços de terceiros de forma estática, sem tokens expostos. Quaisquer integrações futuras sensíveis devem usar proteção de rotas Serverless ou Edge Functions via Vercel.
