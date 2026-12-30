# FinFlow no Firebase

Banco de dados: **Cloud Firestore** (modo Native), região **southamerica-east1**
(São Paulo), plano gratuito Spark.

- Projeto: **FinFlow** (`finflow-e33a1`) — https://console.firebase.google.com/project/finflow-e33a1/overview
- Firestore: https://console.firebase.google.com/project/finflow-e33a1/firestore/databases/-default-/data
- App Web: **FinFlow Web** (configuração em `firebase-config.js`)
- PWA online: https://adrieldourado21-prog.github.io/finflow/ (GitHub
  Pages, instalável no celular; login somente com o Google do dono;
  domínio `adrieldourado21-prog.github.io` já autorizado no Authentication)
- Authentication: login **somente com Google**; por enquanto apenas `adrieldourado21@gmail.com` tem acesso (Administrador)
- Regras de `firestore.rules` publicadas no console em 2026-12-30
  (somente a conta dona do projeto tem acesso)
- Ao publicar o painel em um domínio novo (ex.: GitHub Pages), adicione o
  domínio em Authentication → Settings → Authorized domains, senão o login
  com Google é recusado nesse endereço

## Coleções

As coleções seguem os nomes já usados pelo `index.html` (`COLS`):

| Coleção        | Conteúdo                                             |
| -------------- | ---------------------------------------------------- |
| `clientes`     | Clientes do escritório                               |
| `certificados` | Certificados digitais e vencimentos                  |
| `licencas`     | Licenças e alvarás                                   |
| `obrigacoes`   | Obrigações acessórias (inclusive guias parceladas)   |
| `honorarios`   | Honorários e recebimentos                            |
| `contratos`    | Contrato/honorário por cliente                       |
| `equipe`       | Cadastro da equipe (nome, e-mail, nível, situação)   |
| `config`       | Configurações gerais do escritório                   |
| `usuarios`     | Perfil de acesso por UID do Firebase Authentication  |

## Acesso

- Login com **Firebase Authentication**, somente conta Google.
- Por enquanto, apenas `adrieldourado21@gmail.com` (e-mail verificado) entra,
  como Administrador, sem precisar de documento em `usuarios`.
- Para liberar outra pessoa no futuro, crie um documento `usuarios/{uid}` com
  os campos `nome`, `email`, `nivel` (`Consulta`, `Operador` ou
  `Administrador`) e `status` (`Ativo` para liberar o acesso).
- As regras em `firestore.rules` aplicam: Consulta lê (exceto honorários e
  contratos), Operador lê e escreve dados, Administrador também gerencia
  equipe, usuários e configurações. Sem login ou sem perfil ativo, nada é lido.
- Qualquer outra conta Google que tentar entrar vê a tela de acesso não
  liberado, com o UID para enviar ao administrador.

## Publicar as regras

Com a Firebase CLI logada na conta dona do projeto:

```bash
firebase deploy --only firestore:rules,firestore:indexes
```

## Observações (LGPD)

Os dados ficam na região de São Paulo. Não cadastre dados reais de clientes
antes de ativar o login e publicar as regras acima — em modo de teste o banco
ficaria aberto para qualquer pessoa com a configuração do app.
