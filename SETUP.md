# Instalação — Cyberpunk Profile

## 1. Antes de publicar

Este é um **modelo de perfil futuro**, em inglês. O README de perfil do GitHub exige um repositório público, portanto pode ser visto por qualquer pessoa, mesmo que você não divulgue o link. Mantenha o aviso de prévia até obter as credenciais. Se quiser preparar tudo em privado, use um repositório privado comum e só transfira o conteúdo quando estiver pronto. Não há IDs de credenciais, certificados ou links de projetos inventados.

## 2. Instalar

1. Extraia este ZIP. A pasta `github_cyberpunk` é a raiz dos arquivos do repositório.
2. Crie um repositório público chamado `JoaoS0uza`, exatamente igual ao seu usuário (se já existir, use o existente). Faça backup de arquivos anteriores.
3. Copie `README.md`, `assets/` e `.github/` para a raiz do repositório. O diretório `.github` pode ficar oculto no explorador. Use Git local para preservar a hierarquia. O arquivo `SETUP.md` é opcional.
4. Faça commit e push para a branch padrão. Se for usar Git local, dentro do clone, após copiar os arquivos: `git add README.md assets .github/workflows/snake.yml` / `git commit -m "feat: cyberpunk profile"` / `git push`.
5. Abra https://github.com/JoaoS0uza para conferir. O GitHub só renderiza o perfil quando o repositório com o mesmo nome é público e tem README na raiz.

## 3. Ativar a animação

1. Abra a aba Actions do repositório e habilite workflows se solicitado.
2. Selecione **Generate contribution snake** e clique em **Run workflow** na branch padrão.
3. O workflow gera o SVG com dados reais e atualiza `assets/snake.svg`. O arquivo inicial contém apenas uma mensagem de inicialização, não dados fictícios.
4. Se o push falhar com erro de permissão, confira Settings → Actions → General e as políticas de branch. O workflow solicita apenas `contents: write` para publicar o SVG. Não precisa de PAT. Não desabilite proteções de branch; se o push direto não for permitido, adapte o fluxo para PR ou mantenha o SVG manual.
5. A execução diária está configurada para 04:27 UTC. Para parar, desabilite o workflow. O agendamento é sujeito à disponibilidade e regras do GitHub Actions.

## 4. Personalizar

- Paleta: fundo `#0c1223`, ciano `#22d3ee`, magenta `#e879f9`, roxo `#a78bfa` e bordas `#384466`. Os SVGs em `assets/` são editáveis com qualquer editor de texto ou editor vetorial.
- Quando conquistar uma certificação, substitua `—` na tabela pelo link de verificação real. Remova o aviso de prévia e a indicação TARGET no SVG apenas quando todas as credenciais exibidas tiverem sido conquistadas; alternativamente, ajuste o cartão individual para indicar o status real de cada uma.
- Os seis espaços de projeto têm `COMING SOON`. Troque esse texto por um link real, sem alterar os demais cartões. A seção Connect tem um comentário para LinkedIn, e-mail profissional e portfólio.
- GitHub não permite aplicar CSS próprio à página de perfil inteira; o tema está nos SVGs, badges e widgets. O tema da interface do GitHub é configurado separadamente nas preferências da conta.

## 5. Widgets externos

O README usa serviços públicos, sujeitos a cache, limites e indisponibilidade. Nenhuma estatística foi fabricada. Caso um widget falhe, remova seu bloco `<a>...</a>` ou use uma instância própria do serviço. Não insira tokens em URLs ou no README.

- [Profile README](https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme)
- [Shields](https://shields.io/)
- [Skill Icons](https://github.com/tandpfun/skill-icons)
- [Typing SVG](https://github.com/DenverCoder1/readme-typing-svg)
- [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats)
- [Streak Stats](https://github.com/DenverCoder1/github-readme-streak-stats)
- [Activity Graph](https://github.com/ashutosh00710/github-readme-activity-graph)
- [Trophies](https://github.com/ryo-ma/github-profile-trophy)
- [Contribution Snake](https://github.com/Platane/snk)

O workflow usa ações de terceiros referenciadas por tags de versão. Para maior segurança de cadeia de suprimentos, revise o código e fixe os hashes completos dos commits confiáveis antes de ativar o workflow. A renderização em produção e o workflow não foram executados nesta entrega.
