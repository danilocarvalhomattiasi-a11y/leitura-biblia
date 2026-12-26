# Leitura da Bíblia — Método Pe. Mike Schmitz

Aplicativo web offline (PWA) para acompanhar a leitura diária da Bíblia pelo cronograma oficial de 365 dias da Ascension Press (*The Bible in a Year — Pe. Mike Schmitz / Linha do Tempo da Grande Aventura*), sem pressão de prazo e otimizado para o **Galaxy S24 FE**.

## Recursos

- **Dias 1 a 49 pré-marcados** (até Levítico 25 / Êxodo 35–36 / Salmo 82) — o app abre direto no **Dia 50**.
- **Tela inicial limpa:** apenas o dia atual e os capítulos para tocar e riscar (sem barra de progresso no topo, sem anotações).
- **Tema Claro / Escuro:** alternância com 1 toque no canto superior direito.
- **Aba Plano:** busca rápida (sem exigir acentos), filtro (*Todos / Pendentes / Concluídos*) e filtro por período da Linha do Tempo.
- **Aba Progresso discreta:** contagem (`X de 365 dias`, porcentagem e barras por etapa) **oculta por padrão** atrás do botão de olho (`Mostrar` / `Ocultar`).
- **Atualização & Backup:** botão para copiar resumo do progresso para o chat + exportação/importação de backup `.json`.
- **100% offline** depois da primeira abertura (Service Worker + `localStorage`).

---

## Como publicar no seu GitHub Pages (em 2 minutos, pelo navegador)

1. Acesse [github.com/new](https://github.com/new) e crie um repositório novo (ex.: `leitura-biblia`) — pode deixar **Público** (GitHub Pages gratuito funciona melhor em repositório público; seus dados de progresso ficam salvos apenas no seu celular, nunca no GitHub).
2. Na tela do repositório vazio, clique em **"uploading an existing file"**.
3. Arraste **todos os arquivos** desta pasta para lá:
   - `index.html`
   - `plan-data.js`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon.svg`
   - `icon-192.png`
   - `icon-512.png`
4. Clique no botão verde **"Commit changes"**.
5. No menu do repositório, vá em **Settings → Pages**.
6. Em **Build and deployment → Source**, deixe **Deploy from a branch**, selecione a branch **`main`** (pasta **`/ (root)`**) e clique em **Save**.
7. Aguarde ~1 minuto e seu link ficará no ar em:
   `https://SEU-USUARIO.github.io/leitura-biblia/`

---

## Como instalar como app no Galaxy S24 FE

1. Abra o link `https://SEU-USUARIO.github.io/leitura-biblia/` no **Chrome** do S24 FE.
2. Toque nos **3 pontinhos (⋮)** no canto superior direito → **"Adicionar à tela inicial"** → **"Instalar"**.
3. Pronto! Ele cria o ícone **Bíblia** na sua tela inicial, abre em tela cheia e funciona **mesmo sem internet**.

> **Nota sobre atualizações futuras:** sempre que você quiser alterar algo no app e subir os arquivos atualizados no GitHub, o app no seu S24 FE se atualiza sem apagar nenhum capítulo que você já riscou.
