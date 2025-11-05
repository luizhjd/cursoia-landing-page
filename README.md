# Landing Page - Curso Prático de IA na Saúde

## 📋 Visão Geral

Esta é uma landing page completa e profissional para a plataforma de cursos de Inteligência Artificial para médicos. O design é moderno, responsivo e otimizado para conversão.

## 🎨 Características

### Design
- **Paleta de Cores Profissional:** Azul médico (#0066CC), Verde saúde (#00B894), Laranja energia (#FF6B35)
- **Tipografia Moderna:** Google Fonts - Inter
- **Layout Responsivo:** Mobile-first, adaptável a todos os dispositivos
- **Animações Suaves:** Transições e efeitos de scroll

### Seções Incluídas
1. **Header/Navegação** - Menu sticky com logo e CTAs
2. **Hero Section** - Título impactante com duplo CTA
3. **Seção de Dores** - 3 cards destacando os problemas do público
4. **Seção de Solução** - Apresentação da plataforma e benefícios
5. **Seção de Produtos** - Cards dos cursos com destaque para IA Prime
6. **Seção de Diferenciais** - 4 pilares que tornam o curso único
7. **Tabela Comparativa** - Comparação visual entre planos
8. **FAQ** - Accordion interativo com perguntas frequentes
9. **CTA Final** - Chamada para ação dupla
10. **Footer** - Links úteis, contato e redes sociais

### Funcionalidades JavaScript
- Menu hambúrguer para mobile
- FAQ accordion (expansível)
- Smooth scroll para âncoras
- Animações de entrada dos elementos
- Sistema de tracking de eventos (placeholder)
- Header com sombra dinâmica no scroll

## 🚀 Como Usar

### 1. Estrutura de Arquivos
```
landing_page/
├── index.html      # Estrutura HTML
├── styles.css      # Estilos CSS
├── script.js       # Interatividade JavaScript
└── README.md       # Este arquivo
```

### 2. Abrir Localmente
1. Baixe todos os arquivos para uma pasta
2. Abra o arquivo `index.html` em um navegador moderno
3. Pronto! A página está funcionando

### 3. Publicar Online
Você pode hospedar esta landing page em:
- **Netlify** (recomendado, gratuito)
- **Vercel** (gratuito)
- **GitHub Pages** (gratuito)
- Qualquer servidor web tradicional

## 🎯 Personalização

### Alterar Cores
Edite as variáveis CSS no início do arquivo `styles.css`:
```css
:root {
    --primary-color: #0066CC;      /* Cor principal */
    --secondary-color: #00B894;    /* Cor secundária */
    --accent-color: #FF6B35;       /* Cor de destaque */
}
```

### Alterar Textos
Todos os textos estão no arquivo `index.html`. Busque pela seção desejada e edite diretamente.

### Adicionar Imagens
Substitua os placeholders de ilustração:
1. Adicione suas imagens na pasta
2. No HTML, substitua as divs `.illustration-placeholder` e `.visual-placeholder` por tags `<img>`
3. Exemplo: `<img src="sua-imagem.jpg" alt="Descrição">`

### Integrar com Formulário de Captura
No arquivo `script.js`, há um código comentado para integração com formulários. Descomente e adapte para seu backend ou serviço de email marketing (Mailchimp, RD Station, etc.).

### Adicionar Google Analytics
No `<head>` do `index.html`, adicione:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=SEU-ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'SEU-ID');
</script>
```

## 📱 Responsividade

A landing page é totalmente responsiva e foi testada em:
- ✅ Desktop (1920px+)
- ✅ Laptop (1024px - 1920px)
- ✅ Tablet (768px - 1024px)
- ✅ Mobile (320px - 768px)

## 🔧 Melhorias Futuras Sugeridas

1. **Adicionar Depoimentos Reais** - Incluir fotos e citações de médicos que já fizeram os cursos
2. **Vídeo Explicativo** - Substituir o placeholder por um vídeo de apresentação
3. **Chatbot** - Integrar um chatbot para tirar dúvidas em tempo real
4. **Formulário de Captura** - Adicionar campos para capturar leads (nome, email, especialidade)
5. **Integração com Plataforma de Pagamento** - Conectar os CTAs diretamente com checkout
6. **Blog/Artigos** - Adicionar seção de conteúdo educativo para SEO
7. **Certificações e Selos** - Adicionar logos de instituições parceiras ou certificações

## 🎨 Recursos Visuais Recomendados

Para melhorar ainda mais a landing page, considere adicionar:
- **Ilustrações do "Luizinho"** (personagem Pixar mencionado no contexto)
- **Screenshots da plataforma** de ensino
- **Fotos dos instrutores** médicos
- **Ícones personalizados** (em vez de emojis)
- **Vídeo de demonstração** do agente de secretária WhatsApp

## 📊 Otimização para SEO

Para melhorar o ranqueamento nos buscadores:
1. Adicione meta tags Open Graph para compartilhamento em redes sociais
2. Crie um arquivo `sitemap.xml`
3. Adicione `robots.txt`
4. Otimize as imagens (use formatos WebP)
5. Implemente Schema.org markup para cursos

## 🔒 Conformidade LGPD

Antes de publicar, adicione:
- Banner de cookies
- Política de Privacidade completa
- Termos de Uso detalhados
- Opção de opt-out para tracking

## 📞 Suporte

Para dúvidas ou sugestões sobre esta landing page, entre em contato através do email: contato@cursoia.med.br

---

**Desenvolvido para o Curso Prático de IA na Saúde** 🩺🤖
