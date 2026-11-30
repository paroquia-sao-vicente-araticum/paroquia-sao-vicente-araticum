# Paróquia São Vicente de Paulo — Araticum

Portal da Paróquia São Vicente de Paulo, em Araticum, Ubajara–CE. Esta edição preserva a interface, a fotografia e o conteúdo do portal original, com publicação pelo GitHub Pages.

## Arquivos deste repositório

- `portal-source.zip`: projeto completo, com código-fonte, aparência original, foto, dependências e testes.
- `public/data/content.json`: informações atuais editáveis pelo painel. Este arquivo tem prioridade sobre os dados contidos no ZIP.
- `public/uploads/`: arquivos enviados pelo painel, quando houver.
- `.github/workflows/pages.yml`: prepara o projeto, aplica o conteúdo atual e publica no GitHub Pages.

Para alterar o código, extraia o ZIP, faça a alteração, execute os testes e a compilação e substitua o ZIP no repositório. Para atualizar horários e demais informações, use o painel de gestão.

## Publicação

O workflow `.github/workflows/pages.yml` compila e publica o portal a cada alteração na branch `main`. Em **Settings → Pages → Build and deployment → Source**, selecione **GitHub Actions**. O endereço definitivo aparece nessa mesma página após a primeira publicação.

No plano GitHub Free, use um repositório público. O código, as informações do portal e os arquivos enviados ficam públicos. O projeto não requer assinatura paga, servidor contratado nem domínio próprio. Os limites e termos do GitHub Pages continuam aplicáveis.

## Como atualizar horários, textos, produtos e avisos

1. Abra o portal e entre em **Gestão da paróquia**, no rodapé, ou acrescente `#gestao` ao endereço.
2. Na primeira utilização, abra o link de acesso do GitHub mostrado no painel. Crie um **fine-grained personal access token** somente para este repositório, com a permissão **Contents: Read and write**. Escolha um prazo de validade e selecione apenas o repositório da paróquia.
3. Copie a chave diretamente para o campo de acesso do próprio painel. Ela é enviada somente à API oficial do GitHub e mantida apenas na memória desta aba. Não coloque a chave em mensagens, arquivos, variáveis de build ou no código do site.
4. Edite as informações nos formulários existentes e clique em **Salvar alterações**. O painel envia uma nova versão do conteúdo ao GitHub.
5. Aguarde a publicação automática. A atualização pode levar alguns minutos para aparecer para os visitantes. Em caso de falha, a aba **Actions** do repositório mostra o resultado.

Ao sair ou recarregar a aba, será necessário informar a chave de acesso novamente. Quando ela vencer, crie outra com as mesmas permissões mínimas. Não é necessário compartilhar a senha da conta GitHub.

O conteúdo está em `public/data/content.json`. A revisão impede que uma edição sobrescreva silenciosamente alterações feitas por outra pessoa. Se houver conflito, recarregue os dados no painel antes de reenviar.

## Imagens, músicas e PDFs

O painel aceita imagens JPEG, PNG ou WebP até 8 MB, PDFs até 15 MB e áudios MP3 até 30 MB. Os arquivos são adicionados à pasta `public/uploads/`, com nomes exclusivos. Após o envio, conclua a publicação do formulário que usa o arquivo.

Links externos de liturgia, músicas e documentos continuam dependendo dos respectivos provedores. Quando um provedor impedir o download direto pelo navegador, o portal oferece a abertura do arquivo original. O catálogo de artigos apresenta informações e contato com a secretaria; não processa pagamentos.

## Cópias de segurança

O painel possui exportação dos dados. O histórico de commits do GitHub também conserva as versões publicadas. Uma cópia dos dados não inclui os arquivos de mídia; para uma cópia completa, guarde também o repositório.

Favoritos, contraste, tamanho da fonte e marcações pessoais pertencem ao navegador de cada visitante. Preferências guardadas em um endereço anterior não são transferidas automaticamente para o novo endereço.

## Desenvolvimento

Requer Node.js 22.13 ou posterior. A publicação usa Node.js 24.

```sh
npm ci
npm run dev
npm run build
npm run preview
```

Para testar o painel em uma cópia local, copie `.env.example` para `.env.local` e preencha apenas o nome público da conta, o repositório, a branch e o caminho de publicação. **Nunca inclua uma chave de acesso nesses arquivos.**

No GitHub Actions, esses valores públicos são preenchidos automaticamente a partir do repositório e das configurações do Pages. Não há segredo de implantação a cadastrar.

## Estrutura dentro de portal-source.zip

- `app/page.tsx`: páginas, navegação e funcionalidades do portal.
- `app/globals.css`: aparência original do portal.
- `app/components/AdminPanel.tsx`: formulários de gestão.
- `lib/github-store.ts`: leitura pública e gravação autenticada no GitHub.
- `lib/assets.ts`: resolução de arquivos no caminho de publicação.
- `public/data/content.json`: conteúdo compartilhado.
- `public/images/`: fotografias e recursos originais.
- `.github/workflows/pages.yml`: publicação automática.

## Referências de hospedagem

- [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)
- [Limites do GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [Gerenciar chaves de acesso pessoal](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
