# Caderno — site de estudos

Site estático responsivo publicado no GitHub Pages pela GitHub Action em `.github/workflows/pages.yml`. Não usa Supabase. A aplicação usa Firebase Authentication para cadastro e login com email e senha e Cloud Firestore para perfis, quizzes e chat ao vivo.

## Configurar login e dados

1. Crie um projeto Firebase e adicione um app Web.
2. Em **Authentication → Sign-in method**, ative **Email/Password**. O cadastro pede nome de usuário, email e senha; o login usa email e senha.
3. Em **Authentication → Settings → Authorized domains**, inclua `davizim140.github.io` e `localhost` para desenvolvimento.
4. Crie o banco Firestore em modo de produção.
5. Copie `apiKey`, `authDomain`, `projectId` e `appId` do app Web para `site/site-config.js`. Esses valores são públicos; não coloque senhas de conta de serviço ou tokens nesse arquivo.
6. Publique as regras atualizadas do arquivo `firestore.rules` no Firestore. Pelo Firebase CLI: `firebase deploy --only firestore:rules`.
7. Crie uma conta no site e entre usando email e senha. Os nomes de usuário são exclusivos e ficam reservados na coleção `usernames`.
8. Para dar acesso admin, copie o UID em **Authentication → Users** e crie no Firestore um documento vazio `admins/{UID}`. Se mudou de login Google para email/senha, a conta nova tem outro UID; cadastre o novo UID.
9. Faça commit/push para `main`; a GitHub Action publica a pasta `site` no Pages.
O conteúdo de `site/site-config.js` é público no navegador. A segurança vem das regras do Firestore e do provedor de autenticação, nunca de esconder esses valores.

## Recursos incluídos

- Interface mobile com navegação inferior e painel de usuário.
- Cadastro com nome de usuário, email e senha no Firebase Authentication; entrada por email e senha, com redefinição de senha por email.
- Perfis editáveis e contagem de quizzes concluídos.
- Criação de quizzes pelo administrador e resolução pelos estudantes.
- Chat global em tempo real e mensagens privadas entre duas contas cadastradas.
- Regras Firestore que limitam escrita de quizzes a administradores e leitura de conversas privadas aos participantes.

## Integração Telegram

A página estática não pode guardar o token do bot com segurança. O upload para Telegram requer uma função de servidor (por exemplo, Firebase Cloud Functions) que receba o arquivo, valide o usuário admin e use o token guardado como segredo. Essa integração continua pendente; nenhum token de bot foi adicionado ao site.
