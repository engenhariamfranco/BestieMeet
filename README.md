# BestieMeet ✨

Aplicativo web interativo estilo **When2meet** para grupos de amigas encontrarem o melhor horário para um rolê juntas — sem planilha, sem login e sem precisar de servidor/backend.

## 🌸 Funcionalidades

- **Setup do Rolê:** Edite o nome do evento, local/vibe, duração estimada e adicione datas reais do calendário (ou `+3 próximos dias`).
- **Perfis das Amigas:** Cadastre amigas, alterne entre elas e personalize nome, avatar/emoji e cor de destaque.
- **Grade Interativa com Drag-to-Select:** Clique ou arraste (mouse ou toque) pelos horários das 09h às 23h para marcar ou desmarcar disponibilidade.
- **Mapa de Calor (Heatmap):** Visualização gradual conforme mais amigas podem no mesmo horário, com destaque especial (**👑 100% Match**) quando todas estão livres.
- **Raio-X do Horário:** Ao passar o mouse ou clicar em um bloco, veja quem pode e quem não marcou naquele horário.
- **O Veredito + Calendários:** Ranking automático com o **Top 3 melhores horários** e atalhos para adicionar ao **Google Calendar** ou baixar arquivo **`.ics`** (Apple Calendar / Outlook).
- **Compartilhamento Fácil:** Salva automaticamente no `localStorage`, gera link com hash `#role=...` e código copiável para mandar no WhatsApp e mesclar respostas.

## 🛠️ Tecnologias

- **HTML5 + CSS3** (arquivo único `index.html`)
- **React 18** via CDN + **Babel Standalone**
- **Tailwind CSS** via CDN
- **Lucide Icons** via CDN

## 🚀 Como usar / Publicar no GitHub Pages

1. Coloque o arquivo `index.html` na raiz do repositório.
2. Vá em **Settings > Pages**.
3. Em **Build and deployment > Branch**, selecione a branch principal (`main`) e a pasta `/ (root)`, depois clique em **Save**.
4. Acesse o link gerado em `https://<seu-usuario>.github.io/<nome-do-repositorio>/`.
