# Caderno — site de estudos

Site estático responsivo publicado no GitHub Pages pela GitHub Action em `.github/workflows/pages.yml`. Não usa Supabase. A aplicação usa Firebase Authentication para login Google e Cloud Firestore para perfis, quizzes e chat ao vivo.

## Configurar login e dados

1. Crie um projeto Firebase e adicione um app Web.
2. Em **Authentication → Sign-in method**, habilite Google.
3. Em **Authentication → Settings → Authorized domains**, inclua o domínio do GitHub Pages (`davizim140.github.io`) e `localhost` para desenvolvimento.
4. Crie o banco Firestore em modo de produção.
5. Copie `apiKey`, `authDomain`, `projectId` e `appId` do app Web para `site/site-config.js`. Esses campos identificam o app web; regras do Firestore continuam sendo a barreira de autorização. Nunca coloque credenciais de conta de serviço no site.
6. Publique `firestore.rules` no Firestore. Com Firebase CLI: `firebase deploy --only firestore:rules`.
7. Faça login uma vez com a conta que será administradora. No Firebase Console, copie o UID dessa conta e crie manualmente o documento `admins/{UID}` (pode ser um documento vazio). Somente UIDs listados ali podem criar quizzes. A criação de documentos em `admins` está bloqueada pelas regras do cliente.
8. Faça commit/push para `main`; a GitHub Action publica a pasta `site` no Pages. Para desenvolvimento local, sirva a pasta com um servidor HTTP, por exemplo `python3 -m http.server 8000 --directory site`.

O conteúdo de `site/site-config.js` é público no navegador. A segurança vem das regras do Firestore e do provedor de autenticação, nunca de esconder esses valores.

## Recursos incluídos

- Interface mobile com navegação inferior e painel de usuário.
- Login Google com Firebase Authentication.
- Perfis editáveis e contagem de quizzes concluídos.
- Criação de quizzes pelo administrador e resolução pelos estudantes.
- Chat global em tempo real e mensagens privadas entre duas contas cadastradas.
- Regras Firestore que limitam escrita de quizzes a administradores e leitura de conversas privadas aos participantes.

## Integração Telegram

A página estática não pode guardar o token do bot com segurança. O upload para Telegram requer uma função de servidor (por exemplo, Firebase Cloud Functions) que receba o arquivo, valide o usuário admin e use o token guardado como segredo. Essa integração continua pendente; nenhum token de bot foi adicionado ao site.
