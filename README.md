# Amigo Secreto de Natal — Família Brückmann

Página de sorteio de amigo secreto. Cada pessoa abre o link no próprio aparelho, digita o nome, confere,
e uma bolinha da árvore de Natal vem para a frente, se abre e mostra quem ela tirou — uma única vez.

- Ninguém tira a si mesmo, e ninguém é tirado duas vezes.
- O sorteio é feito na hora, dentro de uma transação do Firestore, então duas pessoas sorteando
  ao mesmo tempo nunca pegam o mesmo nome. O último participante nunca fica só com o próprio nome.
- A página não mostra nenhum nome além do resultado de quem está sorteando.
- A relação completa (quem tirou quem) fica na coleção `pares` do Firestore. As regras impedem
  a página de ler essa coleção; o organizador vê pelo console do Firebase.

Os participantes estão fixos em `index.html`, na constante `NOMES`.

## Colocar no ar

### 1. Firebase (grátis, plano Spark)
1. Entre em <https://console.firebase.google.com> e crie um projeto (o Google Analytics pode ficar desligado).
2. **Authentication** → Começar → **Método de login** → ative **Anônimo**.
3. **Firestore Database** → Criar banco de dados → modo de produção → escolha uma região (ex.: `southamerica-east1`).
4. Em Firestore → **Regras**, apague o que estiver lá, cole o conteúdo de `firestore.rules` e clique em **Publicar**.
5. **Configurações do projeto** (engrenagem) → Seus apps → ícone **Web `</>`** → registre o app
   (não precisa de Hosting) e copie o objeto `firebaseConfig`.
6. Cole esses valores em `firebase-config.js`.
7. Em Authentication → **Configurações** → **Domínios autorizados**, adicione `erikbruckmann1.github.io`.

### 2. GitHub Pages
1. No repositório: **Settings → General → Danger Zone → Change visibility → Public**
   (no plano gratuito, o Pages só funciona em repositório público).
2. **Settings → Pages** → Source: **Deploy from a branch** → Branch `main`, pasta `/ (root)` → Save.
3. Em um ou dois minutos o site fica em `https://erikbruckmann1.github.io/Sorteio_Amigo_Secreto/`.

## Ver a relação ou recomeçar
- **Ver quem tirou quem:** console do Firebase → Firestore → coleção `pares`.
- **Recomeçar o sorteio:** apague o documento `sorteio/estado` e todos os documentos da coleção `pares`.
