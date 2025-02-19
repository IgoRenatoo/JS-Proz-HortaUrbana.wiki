> Padronização de commit

Antes de iniciar um commit, você deve executar os seguintes passos:

1. Verificar se há alterações no repositório remoto:
   <pre>git pull https://github.com/IgoRenatoo/JS-Proz-HortaUrbana.git</pre>

2. Evitar o uso do comando 'git add .' , dar preferência ao gerenciamento pelo `Source Control` ~> CTRL+SHIFT+G

3. Utilizar descrição padronizada

   ```
   "feat: :sparkles: Introduzido recurso X, Adicionado nova funcionalidade Y"

   "feat: :art: Melhorado organização ou formato do código"

   "feat: :lipstick: Atualizado / alterado tudo que envolve design CSS"

   "feat: :construction: Recurso X pendente finalizar desenvolvimento"

   "refactor: :recycle: Refatorado recurso X"

   "chore: :wrench: Alteração nas funcionalidades"

   "fix: :bug: Corrigido bug que causava falha em X"

   "docs: :memo: Atualizado documentação X"

   "deploy: :rocket: Etapa finalizado"
   ```

4. Detalhar o que foi feito na descrição dos commit

   ```
   Segui esse padrão para comentarios

   git commit -m (abre a mensagem com ' " ') "Digite a sua mensagem(enter para adicionar comentarios)
   > (Enter de novo para saltar uma linha)
   > - Descrição do que foi feito
   > - Descrição do que foi feito"(' " 'fecha a mensagem do commit com os comentarios)

   git push para enviar as alterações para a sua branch remota
   ```