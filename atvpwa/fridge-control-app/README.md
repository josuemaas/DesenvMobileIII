# FridgeControl - Website Responsivo com PWA

## Descrição do Projeto

O FridgeControl é um website responsivo desenvolvido para promover um aplicativo de controle de alimentos para geladeira. O projeto foi criado seguindo os requisitos da Atividade 03, implementando um layout responsivo com FlexBox e funcionalidades de Progressive Web App (PWA).

## Tema Escolhido

**Aplicativo de Controle de Alimentos para Geladeira** - Uma solução digital para ajudar usuários a organizar sua geladeira, controlar validades e reduzir desperdícios alimentares.

## Tecnologias Utilizadas

- **HTML5**: Estrutura semântica e acessível
- **CSS3**: Estilização com FlexBox para layout responsivo
- **JavaScript**: Interatividade e funcionalidades PWA
- **PWA**: Manifest.json e Service Worker para instalação como app

## Estrutura do Projeto

```
fridge-control-app/
├── index.html          # Página principal
├── styles.css          # Estilos CSS com FlexBox
├── script.js           # JavaScript para interatividade
├── manifest.json       # Manifesto PWA
├── sw.js              # Service Worker
├── icon-192x192.png   # Ícone PWA 192x192
├── icon-512x512.png   # Ícone PWA 512x512
├── upload/            # Pasta com imagens
└── README.md          # Documentação
```

## Funcionalidades Implementadas

### Layout Responsivo
- Design adaptável para desktop, tablet e mobile
- Uso extensivo de FlexBox para organização dos elementos
- Menu hamburger para dispositivos móveis
- Grid responsivo para cards e seções

### Componentes da Página
- **Header**: Navegação fixa com logo e menu
- **Hero Section**: Seção principal com call-to-action
- **Features**: Cards com benefícios do aplicativo
- **App Features**: Funcionalidades detalhadas
- **Tips**: Dicas de organização da geladeira
- **About**: Informações sobre o projeto
- **Footer**: Rodapé com links e contatos

### Progressive Web App (PWA)
- **Manifest.json**: Configurado com nome, ícones, cores e modo de exibição
- **Service Worker**: Cache de recursos para funcionamento offline
- **Ícones**: Gerados em tamanhos 192x192 e 512x512 pixels
- **Instalável**: Pode ser instalado como app nativo

### Interatividade
- Navegação suave entre seções
- Menu hamburger responsivo
- Animações de hover nos cards
- Botões interativos com feedback visual
- Scroll suave para âncoras

## Responsividade

O website foi testado e funciona perfeitamente em:
- **Desktop**: 1200px+ (layout completo)
- **Tablet**: 768px-1199px (adaptação de grid)
- **Mobile**: 320px-767px (layout em coluna única)

### Breakpoints Principais
- `@media (max-width: 768px)`: Tablet e mobile
- `@media (max-width: 480px)`: Mobile pequeno

## Como Executar

1. Clone ou baixe os arquivos do projeto
2. Abra um terminal na pasta do projeto
3. Execute um servidor HTTP local:
   ```bash
   python3 -m http.server 8000
   ```
4. Acesse `http://localhost:8000` no navegador

## Recursos PWA

### Instalação
O website pode ser instalado como aplicativo nativo através do navegador, oferecendo:
- Ícone na tela inicial
- Funcionamento em tela cheia
- Cache offline básico
- Experiência similar a app nativo

### Manifest.json
Configurado com:
- Nome completo e abreviado
- Descrição do aplicativo
- Ícones em múltiplos tamanhos
- Cores de tema e fundo
- Modo de exibição standalone
- Shortcuts para funcionalidades

## Acessibilidade

- Estrutura HTML semântica
- Contraste adequado de cores
- Navegação por teclado
- Meta tags apropriadas
- Textos alternativos para imagens

## Otimizações

- Imagens otimizadas para web
- CSS minificado e organizado
- JavaScript modular e eficiente
- Cache de recursos via Service Worker
- Meta tags para SEO

## Autor

Desenvolvido como parte da Atividade 03 - Website Responsivo com FlexBox e PWA.

## Licença

Este projeto foi desenvolvido para fins educacionais.

