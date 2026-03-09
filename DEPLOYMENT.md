# Deployment Instructions - Banco do Nordeste Presentation

## Project Status
✅ **Presentation Ready**: `/index.html`  
✅ **Configuration**: `vercel.json`  
✅ **Git Ignore**: `.gitignore`

## Local Testing
```bash
# Start a simple HTTP server
python3 -m http.server 8000

# Then open in browser
open http://localhost:8000
```

## Deployment Option 1: GitHub Pages
```bash
# Push to GitHub repo with GitHub Pages enabled
git init
git add .
git commit -m "feat: Banco do Nordeste presentation - Liderança Ágil e Data Driven na Era da IA"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/banco-nordeste-presentation
git push -u origin main

# Enable GitHub Pages in settings (deploy from main branch)
```

## Deployment Option 2: Vercel (GUI)
1. Visit: https://vercel.com/dashboard
2. Click "New Project"
3. Import from GitHub repo above
4. Deploy

## Deployment Option 3: Netlify
```bash
npm install -g netlify-cli

# Login (opens browser)
netlify login

# Deploy
netlify deploy --prod --dir=.
```

## Deployment Option 4: Manual Vercel Link
```bash
# This requires interactive terminal access
vercel link
vercel deploy --prod
```

## Content Overview

### Presentation Structure (13 Slides)
1. **Capa** - Introduction
2. **Contexto** - Current scenario and urgency  
3. **Três Pilares** - Agile Mindset, Data-Driven, Humanized Leadership
4. **Cenário da IA** - Yesterday/Today/Tomorrow timeline
5. **Fundamentos de Liderança Ágil** - 5 core principles
6. **Mindset Ágil** - Traditional vs Agile mentality
7. **Cultura Data Driven** - Decision-making framework
8. **5 Competências do Líder Digital** - AI literacy, data literacy, communication, emotional intelligence, continuous learning
9. **Transformação e Evolução Contínua** - Implementation timeline
10. **Estrutura do Workshop** - 4 interactive 15-minute blocks
11. **Resultados Esperados** - Individual and organizational impact
12. **Próximos Passos** - Implementation roadmap
13. **Contato** - Facilitator information

### Design Features
- **Colors**: Banco do Nordeste red (#C41E3A) + green accents (#00A878)
- **Typography**: Modern sans-serif (Inter, Outfit)
- **Effects**: Glassmorphism, gradients, smooth animations
- **Navigation**: Arrow keys + click buttons
- **Responsive**: Works on all screen sizes

## Next Steps
Choose deployment option above and make presentation live!
