# FinFlow

Controle de vencimentos para escritório de contabilidade (setor societário): certificados digitais, licenças e alvarás, obrigações acessórias (inclusive guias parceladas, como DAM) e honorários. Inclui painel, relatórios em PDF e Excel, avisos por WhatsApp e menu de configurações.

## Como usar

PWA (app instalável) de página única (`index.html`), sem etapa de build,
conectado ao Firebase (Cloud Firestore + login com Google) e publicado no
GitHub Pages: https://adrieldourado21-prog.github.io/finflow/
(repositório público; os dados ficam no Firebase e só a conta Google do
dono acessa)

No celular, abra o link e toque em **Instalar app** (ou "Adicionar à tela
inicial") para usar como aplicativo. Para republicar após alterações,
envie os arquivos para a branch `main` deste repositório (Pages: branch
`main`, pasta raiz). A pasta `public/` guarda uma cópia pronta para
Firebase Hosting, se um dia migrar.

## Dados e acesso

- Os dados ficam no Cloud Firestore do projeto `finflow-e33a1`
  (região `southamerica-east1`, São Paulo). Detalhes em [FIREBASE.md](FIREBASE.md).
- O acesso é **somente com conta Google** e, por enquanto, apenas
  `adrieldourado21@gmail.com` entra (Administrador). As regras em
  `firestore.rules` bloqueiam qualquer outra conta.
- Para uso em equipe no futuro, níveis Consulta, Operador e Administrador
  já estão previstos nas regras (documento `usuarios/{uid}`).
- Sem o `firebase-config.js` ao lado, a página volta ao modo local
  (localStorage, sem controle de acesso) — não use esse modo com dados
  reais de clientes.

## Bibliotecas externas (CDN)

Firebase (app/auth/firestore), jsPDF, jsPDF-AutoTable e SheetJS, e fontes do
Google Fonts. É preciso estar online para entrar, sincronizar e gerar PDF/Excel.
