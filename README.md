# Gestão Docente — Montese

Sistema de controle docente em HTML, CSS e JavaScript. Não requer Node.js, instalação de dependências ou serviço de banco de dados.

## Publicar no GitHub Pages

1. Crie um novo repositório em https://github.com/new. Sugestão de nome: `GESTAO_DOCENTE_2027`.
2. Extraia o ZIP. Envie **os arquivos dentro dele**, diretamente para a raiz do repositório (não envie o ZIP como arquivo único).
3. Confirme o commit na branch `main`.
4. Abra **Settings > Pages**.
5. Em **Build and deployment > Source**, selecione **Deploy from a branch**.
6. Escolha a branch `main` e a pasta `/(root)`, e clique em **Save**.
7. Aguarde a publicação e abra o endereço que aparecer em Settings > Pages.

Documentação oficial: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Carregar a base de dados privada

Por segurança, a versão publicável começa vazia. Depois que o sistema abrir:
1. Acesse **Dados e backup**.
2. Clique **Restaurar backup**.
3. Selecione o arquivo `Backup_Inicial_Gestao_Docente_PRIVADO.json` recebido separadamente.
4. Confirme a restauração.

O backup inicial contém os 24 professores, 6 turmas e 139 registros que foram extraídos das planilhas. Ele reflete a base original, não alterações feitas posteriormente no navegador. Se você já editou a base na versão anteriormente publicada, abra aquela versão, exporte um backup atualizado e restaure esse arquivo na nova versão.

## Arquivos

- `index.html`: página principal e navegação.
- `style.css`: aparência e layout responsivo.
- `app.js`: cadastros, calendário, gráficos, conflitos, importação Excel e exportações.
- `seed.js`: base inicial vazia.
- `.nojekyll`: sinaliza publicação de arquivos estáticos sem processamento Jekyll.
- `.gitignore`: ajuda a evitar versionar backups, planilhas e dados privados.

## Privacidade e segurança

O GitHub Pages normalmente é público, inclusive quando o repositório é privado em planos que permitem isso. Não publique backups, planilhas originais, nomes, telefones ou informações dos docentes no código. Os dados carregados pelo sistema são armazenados localmente no navegador (localStorage), não em um servidor de banco de dados. A versão GitHub não possui login nem sincronização entre computadores. Não compartilhe o navegador/perfil com outras pessoas se nele houver dados institucionais. Exporte backups regularmente e mantenha-os em local seguro. Se precisar de acesso autenticado e compartilhado entre coordenadores, utilize uma solução com autenticação e banco de dados.

A importação de novas planilhas exige o modelo de colunas compatível com as planilhas utilizadas; os conflitos calculados consideram apenas os dias e horários registrados. Feriados e recessos devem ser cadastrados.

## Uso local

Extraia a pasta e abra `index.html` em um navegador moderno, ou abra o site publicado. Os registros de cada endereço são independentes: para migrar de um endereço para outro, exporte e restaure o backup.
