# Site Talita Karasinski - Psicóloga

Site institucional one-page para a psicóloga Talita Karasinski, especialista em Terapia Sistêmica Familiar.

## 📋 Estrutura do Projeto

```
site-psicologia/
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos completos
├── images/             # Pasta para imagens (adicionar imagens reais aqui)
│   ├── logo.png        # Logo da psicóloga (opcional)
│   ├── profile.jpg     # Foto profissional
│   └── hero-background.jpg  # Imagem de fundo do hero
└── README.md           # Este arquivo
```

## 🎨 Paleta de Cores

Baseada na imagem fornecida (fundo turquesa):

- **Turquesa Principal**: `#5FCCC5`
- **Turquesa Escuro**: `#4DB8B3`
- **Turquesa Claro**: `#7FD9D4`
- **Verde-Azulado**: `#3A9D99`
- **Neutras**: Branco, cinzas

## 🖼️ Imagens Necessárias

### 1. Foto de Perfil (`images/profile.jpg`)
- **Formato**: JPG ou PNG
- **Dimensões recomendadas**: 800x1000px (proporção 3:4)
- **Descrição**: Foto profissional da psicóloga
- **Nota**: Atualmente há um placeholder turquesa. Substitua por uma foto real.

### 2. Imagem de Fundo Hero (`images/hero-background.jpg`)
- **Formato**: JPG
- **Dimensões recomendadas**: 1920x1080px
- **Descrição**: Imagem suave relacionada a terapia, autoconhecimento, ou natureza
- **Nota**: Opcional. O hero já tem um gradiente turquesa que funciona bem sozinho.

### 3. Logo (Opcional - `images/logo.png`)
- **Formato**: PNG com fundo transparente
- **Dimensões recomendadas**: 200x200px
- **Descrição**: Logo da psicóloga (se houver)
- **Nota**: Atualmente usa apenas o nome em texto estilizado.

## 🔧 Personalizações Necessárias

### 1. Informações de Contato

No arquivo `index.html`, substitua os dados temporários pelos reais:

**WhatsApp** (3 ocorrências):
```html
<!-- Atual: -->
https://wa.me/5541912345678

<!-- Substituir pelo número real -->
```

**Redes Sociais**:
```html
<!-- Instagram -->
https://instagram.com/psi.teste  → Substituir pelo @ real

<!-- Facebook -->
https://facebook.com/psi.test  → Substituir pelo perfil real

<!-- Email -->
teste@gmail.com  → Substituir pelo email real
```

### 2. Número do CRP

No footer, adicionar o número do CRP:
```html
<p>Psicóloga CRP XXXX/XX</p>
<!-- Substituir XXXX/XX pelo número real -->
```

### 3. Adicionar Imagens Reais

1. Adicione as imagens na pasta `images/`
2. As referências já estão corretas no HTML:
   - `images/profile.jpg` - Foto de perfil
   - `images/hero-background.jpg` - Fundo do hero (opcional)

## 🚀 Como Usar

### Visualizar Localmente

1. Abra o arquivo `index.html` em qualquer navegador
2. Ou use um servidor local:
   ```bash
   # Com Python
   python -m http.server 8000

   # Com Node.js (http-server)
   npx http-server
   ```

### Publicar Online

#### Opção 1: GitHub Pages (Gratuito)
1. Crie um repositório no GitHub
2. Faça upload dos arquivos
3. Ative GitHub Pages nas configurações
4. Acesse via: `https://seuusuario.github.io/nome-repositorio`

#### Opção 2: Netlify (Gratuito)
1. Acesse [netlify.com](https://netlify.com)
2. Arraste a pasta do projeto
3. Site publicado automaticamente

#### Opção 3: Vercel (Gratuito)
1. Acesse [vercel.com](https://vercel.com)
2. Importe o projeto
3. Deploy automático

## 📱 Funcionalidades

### ✅ Implementado

- [x] Design responsivo (mobile, tablet, desktop)
- [x] Navegação suave entre seções
- [x] Botão WhatsApp flutuante
- [x] Links para redes sociais
- [x] Menu mobile (hambúrguer)
- [x] Seções: Hero, Sobre, Áreas de Atuação, Experiência, Contato
- [x] Cores baseadas na paleta turquesa fornecida
- [x] Animações suaves (hover, scroll)
- [x] Acessibilidade (navegação por teclado, contraste)
- [x] Meta tags SEO e Open Graph

### 🎯 Seções do Site

1. **Header/Navegação**: Menu fixo com links para seções
2. **Hero**: Frase principal "Curar-se é o primeiro passo" + CTA WhatsApp
3. **Sobre**: Biografia e credenciais
4. **Áreas de Atuação**: 6 cards com especialidades
5. **Experiência**: Timeline profissional
6. **Call-to-Action**: Botão destacado para contato
7. **Footer**: Contatos e redes sociais

## 🎨 Tipografia

- **Títulos**: Poppins (Google Fonts)
- **Corpo**: Open Sans (Google Fonts)

## 📦 Dependências Externas

- **Google Fonts**: Poppins e Open Sans
- **Font Awesome 6.4.0**: Ícones de redes sociais

Ambos carregados via CDN (sem necessidade de instalação).

## ✏️ Customizações Futuras

### Adicionar Favicon

1. Crie um ícone 32x32px
2. Adicione no `<head>`:
```html
<link rel="icon" type="image/png" href="images/favicon.png">
```

### Adicionar Google Analytics

No final do `<body>`:
```html
<script async src="https://www.googletagmanager.com/gtag/js?id=UA-XXXXXXXXX-X"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'UA-XXXXXXXXX-X');
</script>
```

### Adicionar Mais Seções

Exemplos de seções que podem ser adicionadas:
- Blog/Artigos
- Depoimentos de pacientes
- Perguntas Frequentes (FAQ)
- Galeria de fotos do consultório
- Formulário de contato

## 🐛 Suporte

Para reportar problemas ou sugerir melhorias, entre em contato.

## 📄 Licença

© 2026 Talita Karasinski. Todos os direitos reservados.

---

**Desenvolvido com** ❤️ **usando HTML5, CSS3 e JavaScript puro**
