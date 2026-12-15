# Instalação — Unix Terminal Profile

## Substituir a versão anterior

1. Faça backup do seu repositório de perfil. Dentro do clone, confira `git remote -v` (deve apontar para `JoaoS0uza/JoaoS0uza`), `git status` e `git branch --show-current`.
2. Extraia o ZIP e copie o conteúdo de `github_unix_profile` para a raiz do clone, substituindo os arquivos de mesmo nome. Preserve `.git`.
3. Os antigos `assets/banner.svg` e `assets/certifications.svg` não são mais usados. Se forem apenas os arquivos da versão anterior, remova-os com `git rm --ignore-unmatch assets/banner.svg assets/certifications.svg`.
4. Confira as alterações e publique (não use force push):

```cmd
git add README.md SETUP.md assets .github/workflows/snake.yml
git status
git commit -m "Redesign profile - Unix Terminal"
git push
```

O repositório precisa ser público, com README na raiz, para aparecer no perfil. O aviso de prévia das credenciais deve permanecer enquanto elas não tiverem sido obtidas; não divulgue links de verificação fictícios.

## Snake

Em Actions, selecione **Generate contribution snake** e execute **Run workflow** na branch padrão. O workflow usa dados reais do GitHub, substitui `assets/snake.svg` e tenta publicar a atualização diariamente. As regras de proteção da branch podem impedir push direto; adapte para PR caso necessário. Não desabilite proteções. Revise as ações de terceiros e fixe hashes confiáveis antes de ativar. Não é preciso adicionar um PAT. A primeira imagem é apenas uma mensagem de inicialização.

## Personalização

Paleta: fundo #101413, verde #9acc91, texto #e0e4e1, cinza #a4afa8, borda #34403a. O banner PNG é exatamente o aprovado; os outros recursos locais são SVGs editáveis. A lista de certificações usa badges de texto com ícones de marca quando disponíveis, não imagens oficiais de credenciais. Substitua as células de verificação por links reais após emissão e os placeholders de projetos por links aos repositórios. O tema escuro da interface inteira do GitHub é definido separadamente em Settings > Appearance.

## Serviços externos

Os badges, typing, stats, streak, gráfico e trophies dependem de serviços externos; podem falhar ou sofrer limites. Trophies fica em uma seção recolhível. Nenhum dado de atividade foi inventado. Remova o bloco de um widget se ficar indisponível. Não coloque tokens nas URLs.

- https://docs.github.com/en/account-and-profile/how-tos/profile-customization/managing-your-profile-readme
- https://shields.io/
- https://github.com/DenverCoder1/readme-typing-svg
- https://github.com/anuraghazra/github-readme-stats
- https://github.com/DenverCoder1/github-readme-streak-stats
- https://github.com/ashutosh00710/github-readme-activity-graph
- https://github.com/ryo-ma/github-profile-trophy
- https://github.com/Platane/snk

Verificação local: referências aos assets, sintaxe XML dos SVGs, YAML e integridade ZIP. Não houve execução do workflow nem teste de renderização no GitHub.


## V3 — Large monochrome toolkit logos

Copy README.md and the new assets/toolkit folder into the existing repository. Do not remove .git. The new section uses 17 local recolored SVGs and 7 Iconify SVG URLs. The latter require the external service to be available.

```cmd
git add README.md assets/toolkit
git commit -m "Use monochrome technology logos"
git push
```
