# Guia de manutenção do perfil

Este documento explica como manter o `README.md` e os arquivos deste repositório de perfil atualizados. Todas as instruções usam Markdown e HTML compatíveis com o GitHub.

## Estrutura do repositório

```text
diegovieiradv/
├── README.md
├── assets/
│   ├── banner/
│   │   └── github-profile-banner.svg
│   ├── projects/        # imagens de projetos (quando existirem)
│   ├── certifications/  # imagens de certificações (quando existirem)
│   └── profile/         # outras imagens do perfil (quando existirem)
└── docs/
    └── README-MAINTENANCE.md
```

> O GitHub não cria as pastas vazias automaticamente. Mantenha o arquivo `.gitkeep` apenas enquanto uma pasta ainda não tiver arquivos reais.

## Como trocar o banner

1. Edite o arquivo `assets/banner/github-profile-banner.svg` em um editor de SVGs (Inkscape, Figma ou até um editor de texto).
2. Mantenha o `viewBox` (`0 0 1200 360`) para que a proporção seja preservada em desktop e celular.
3. Prefira fontes de sistema (`Arial`, `sans-serif`) — fontes externas não carregam quando o SVG é exibido no GitHub.
4. Não use animações nem scripts: o GitHub não os executa em SVGs exibidos como imagem.
5. Para substituir por outro arquivo, troque apenas o caminho no `README.md`:

```markdown
<img src="assets/banner/github-profile-banner.svg" alt="..." width="100%" />
```

> Se criar um banner em PNG, salve em `assets/banner/` e use o mesmo caminho relativo. PNG não precisa ter fundo transparente se o layout já estiver pronto.

## Como atualizar os projetos

A lista de projetos fica na seção **Projetos em destaque** do `README.md`, em uma tabela.

1. Adicione ou remova linhas na tabela.
2. Mantenha entre seis e oito projetos para o perfil não ficar extenso.
3. Use apenas repositórios que realmente existem e são públicos. Verifique a URL antes de incluir.
4. Não invente links de demonstração — só adicione uma demonstração se ela existir de fato.
5. Para imagens de projetos, salve capturas reais em `assets/projects/` e referencie com caminho relativo.

Coluna da tabela:

```markdown
| **Nome do projeto** | Descrição curta | Tecnologias | [Ver no GitHub](https://github.com/SEU_USUARIO/nome-do-repositorio) |
```

## Como adicionar uma certificação

A seção **Formação e certificações** tem três blocos: formação acadêmica, certificações e cursos complementares.

1. Adicione um item na lista do bloco correto.
2. Para certificações com badge simples, use um badge de texto (Shields.io):

```markdown
<img src="https://img.shields.io/badge/Nome%20da%20Certificacao-COR?style=flat" alt="Nome da Certificacao" />
```

3. Não crie badges que simulem certificações oficiais inexistentes.
4. Se tiver o comprovante, salve a imagem em `assets/certifications/` e referencie com caminho relativo.
5. Só informe datas que estejam confirmadas.

## Como mudar a lista de tecnologias

A seção **Tech Stack** usa duas formas de exibição:

- **Linhas de ícones** (Skill Icons) para tecnologias com ícone disponível:

```markdown
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java,spring&theme=dark" />
  <img src="https://skillicons.dev/icons?i=java,spring&theme=light" alt="Java e Spring" />
</picture>
```

  Os nomes dos ícones ficam na URL (`i=java,spring`). Consulte a lista em <https://skillicons.dev>.

- **Badges** (Shields.io) para tecnologias sem ícone dedicado:

```markdown
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat&logo=spring&logoColor=white" alt="Spring Security" />
```

Regras:

- Só liste tecnologias que você realmente usa ou estuda.
- Não adicione ferramentas fora do seu foco atual.
- Use o `<picture>` para que os ícones se adaptem ao tema claro e escuro.

## Como verificar links quebrados

1. Abra o `README.md` no GitHub e clique em todos os links (GitHub, LinkedIn, e-mail, repositórios, badges).
2. Para conferir rapidamente os repositórios listados, use o comando:

```bash
gh repo view diegovieiradv/NOME-DO-REPOSITORIO
```

3. Para verificar o status HTTP de links externos:

```bash
curl -s -o /dev/null -w "%{http_code}" https://link-externo.com
```

4. `200` significa que a URL responde; `000` ou `404` indica problema. Alguns serviços bloqueiam requisições de servidores — nesse caso, confirme abrindo no navegador.

## Como atualizar estatísticas

As imagens de estatísticas usam serviços externos com o usuário `diegovieiradv`:

| Bloco | Serviço | Parâmetro |
|---|---|---|
| GitHub Stats e Top Languages | `github-readme-stats.vercel.app` | `username=diegovieiradv` |
| Sequência de contribuições | `streak-stats.demolab.com` | `user=diegovieiradv` |
| Gráfico de atividade | `github-readme-activity-graph.vercel.app` | `username=diegovieiradv` |

- As imagens atualizam sozinhas; não é preciso alterar nada com frequência.
- O contador de visitas (`komarev.com`) também é automático.
- Se um serviço ficar instável, procure a alternativa oficial atual e substitua apenas a URL da imagem.

## Como adicionar uma nova imagem

1. Salve a imagem em uma das pastas de `assets/`, de acordo com o tipo (projetos, certificações, perfil).
2. Use nomes simples, sem espaços e em minúsculas (ex.: `assets/projects/projeto-alura.png`).
3. Referencie com caminho relativo no `README.md`:

```markdown
<img src="assets/projects/projeto-alura.png" alt="Captura de tela do projeto" />
```

4. Preencha sempre o atributo `alt` com uma descrição curta.
5. Prefira PNG ou SVG; evite arquivos muito grandes (o GitHub aceita até 25 MB por arquivo).

## Como manter o README organizado

- Mantenha a ordem das seções: cabeçalho, sobre mim, tech stack, projetos, formação, trajetória, estudos, objetivos, estatísticas e contato.
- Centralize apenas as seções de cabeçalho, estatísticas e contato; o restante em texto corrido para boa leitura.
- Use no máximo oito projetos em destaque.
- Revise a ortografia e o Markdown após cada alteração.
- Não deixe placeholders como `SEU_USUARIO` ou `SEU_EMAIL`.
- Faça `git add` apenas dos arquivos alterados e crie commits com mensagens claras e convencionais.

## Exemplo rápido de fluxo

```bash
# Após alterar o README
git add README.md
git commit -m "feat: update featured projects"
git push
```
