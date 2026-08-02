# Guia de manutenção do perfil

Este documento explica como manter o `README.md` e os arquivos deste repositório de perfil atualizados. Todas as instruções usam Markdown e HTML compatíveis com o GitHub.

## Estrutura do repositório

```text
diegovieiradv/
├── README.md
├── assets/
│   ├── banner/
│   │   ├── github-profile-banner.svg   # arquivo editável (fonte do banner)
│   │   └── github-profile-banner.png   # usado no README (compatibilidade)
│   ├── projects/        # imagens reais de projetos (criar apenas quando existirem)
│   ├── certifications/  # imagens reais de certificações (criar apenas quando existirem)
│   └── profile/         # outras imagens do perfil (criar apenas quando existirem)
└── docs/
    └── README-MAINTENANCE.md
```

> O GitHub não rastreia pastas vazias. Não use `.gitkeep` desnecessariamente: crie uma subpasta de `assets/` apenas quando houver um arquivo real para armazenar nela.

## Como alterar o banner

O banner existe em duas versões:

- `assets/banner/github-profile-banner.svg` — arquivo-fonte, editável.
- `assets/banner/github-profile-banner.png` — imagem usada no `README.md` (maior compatibilidade).

Para alterar:

1. Edite o SVG em um editor de SVGs (Inkscape, Figma) ou editor de texto.
2. Mantenha o `viewBox` (`0 0 1200 360`) para preservar a proporção em desktop e celular.
3. Use apenas fontes de sistema (`'Segoe UI'`, `system-ui`, `Arial`, `sans-serif`, `Consolas`, `monospace`). Fontes externas não carregam no GitHub.
4. Não use animações nem scripts: o GitHub não os executa em SVGs exibidos como imagem.
5. Após editar o SVG, gere um novo PNG (veja abaixo).

### Converter o SVG em PNG

Com `rsvg-convert` (pacote `librsvg2-bin` no Ubuntu/Debian):

```bash
rsvg-convert \
  --width 1200 \
  --height 360 \
  assets/banner/github-profile-banner.svg \
  --output assets/banner/github-profile-banner.png
```

Sem `rsvg-convert` instalado, use uma alternativa com Node.js:

```bash
npx @resvg/resvg-js-cli \
  --width 1200 --height 360 \
  assets/banner/github-profile-banner.svg \
  --output assets/banner/github-profile-banner.png
```

Confira as dimensões do PNG (devem ser 1200×360) e abra o arquivo para verificar a aparência antes de commitar.

### Referência no README

O PNG é referenciado no topo do `README.md`:

```html
<div align="center">
  <img
    src="./assets/banner/github-profile-banner.png"
    alt="Banner do perfil de Diego Vieira de Souza — Java Back-end Developer | Full Stack Developer"
    width="100%"
  />
</div>
```

## Como adicionar ou remover tecnologias

A seção **Tech Stack** usa duas formas de exibição:

- **Linhas de ícones** (Skill Icons) para as tecnologias principais. Os nomes dos ícones ficam na URL (`i=java,spring`). Consulte a lista em <https://skillicons.dev>.

```markdown
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=java,spring&theme=dark" />
  <img src="https://skillicons.dev/icons?i=java,spring&theme=light" alt="Java e Spring" />
</picture>
```

- **Badges menores** (Shields.io) para bibliotecas e conhecimentos complementares:

```markdown
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat&logo=spring&logoColor=white" alt="Spring Security" />
```

Regras:

- Só liste tecnologias que você realmente usa ou estuda.
- Diferencie tecnologias principais (ícones grandes) de conhecimentos complementares (badges pequenos).
- Não adicione ferramentas fora do foco atual. **Não liste GitHub Actions sem uso real.**
- Não declare domínio avançado de assuntos em nível introdutório (ex.: Kubernetes, microsserviços).

## Como atualizar os projetos

A seção **Projetos em destaque** usa cards HTML em duas colunas (uma tabela simples). Cada card contém: nome, descrição curta, badges da stack e botão de repositório.

Para adicionar um projeto:

1. Escolha um repositório público e real (você é o autor ou contribuidor).
2. Adicione um `<td width="50%" valign="top">` na tabela, mantendo o mesmo padrão dos cards existentes.
3. Descreva em uma a três linhas, sem exageros.
4. Use apenas badges de tecnologias presentes no projeto.
5. Valide a URL antes de incluir.
6. Mantenha entre seis e oito projetos para o perfil não ficar extenso.

Estrutura de um card:

```html
<td width="50%" valign="top">
  <div align="center">
    <b><a href="URL_DO_REPOSITORIO">Nome do Projeto</a></b>
    <br />
    <sub><em>Etiqueta curta</em></sub>
    <br /><br />
    <sub>Descrição curta do projeto.</sub>
    <br /><br />
    <img src="https://img.shields.io/badge/Tecnologia-COR?style=flat&logo=...&logoColor=white" alt="Tecnologia" />
    <br /><br />
    <a href="URL_DO_REPOSITORIO"><img src="https://img.shields.io/badge/Ver%20reposit%C3%B3rio-181717?style=for-the-badge&logo=github&logoColor=white" alt="Ver repositório" /></a>
  </div>
</td>
```

Não invente links de demonstração — adicione um botão de demonstração apenas se existir uma URL real publicada.

## Como adicionar uma imagem de projeto

1. Capture uma **captura real** do projeto (nunca use imagem falsa ou genérica).
2. Salve em `assets/projects/` com nome simples e em minúsculas (ex.: `assets/projects/infohub-ai.png`).
3. Referencie com caminho relativo e `alt` descritivo:

```markdown
<img src="assets/projects/infohub-ai.png" alt="Captura de tela do InfoHub AI" />
```

4. Prefira PNG; evite arquivos muito grandes (o GitHub aceita até 25 MB por arquivo).

## Como adicionar uma certificação

A seção **Formação e certificações** tem três blocos: formação acadêmica, certificação oficial e formações/cursos complementares.

1. Adicione o item no bloco correto. **Não transforme cursos em certificações oficiais.**
2. Para a certificação oficial (badge simples), use Shields.io:

```markdown
<img src="https://img.shields.io/badge/Nome%20da%20Certificacao-COR?style=flat" alt="Nome da Certificacao" />
```

3. Não crie badges que simulem certificações oficiais inexistentes.
4. Se tiver o comprovante, salve a imagem em `assets/certifications/` e referencie com caminho relativo.
5. Só informe datas que estejam confirmadas.

## Como corrigir links

1. Abra o `README.md` no GitHub e clique em todos os links (GitHub, LinkedIn, e-mail, repositórios, badges).
2. Para conferir rapidamente os repositórios listados:

```bash
gh repo view diegovieiradv/NOME-DO-REPOSITORIO
```

3. Para verificar o status HTTP de um link externo:

```bash
curl -s -o /dev/null -w "%{http_code}" https://link-externo.com
```

4. `200` significa que a URL responde; `000` ou `404` indica problema. Alguns serviços bloqueiam requisições de servidores — confirme abrindo no navegador.

## Como atualizar as estatísticas

As imagens de estatísticas usam serviços externos com o usuário `diegovieiradv`:

| Bloco | Serviço | Parâmetro |
|---|---|---|
| GitHub Stats e Top Languages | `github-readme-stats.shion.dev` | `username=diegovieiradv` |
| Sequência de contribuições | `streak-stats.demolab.com` | `user=diegovieiradv` |
| Gráfico de atividade | `github-readme-activity-graph.vercel.app` | `username=diegovieiradv` |
| Contador de visitas | `komarev.com` | `username=diegovieiradv` |

> **Atenção:** o serviço público original (`github-readme-stats.vercel.app`) foi pausado e está instável. O `README.md` usa o espelho público `github-readme-stats.shion.dev` (fork compatível). Se esse espelho deixar de funcionar, procure outra alternativa atual ou faça self-host (deploy próprio do projeto `github-readme-stats` na Vercel).

- As imagens atualizam sozinhas; não é preciso alterar nada com frequência.
- O contador de visitas também é automático.
- As estatísticas de linguagens refletem apenas repositórios públicos e **não** representam nível de experiência.

## Como verificar a renderização no GitHub

1. Faça `git push` e abra `https://github.com/diegovieiradv`.
2. Verifique o banner, os ícones, os badges e os cards de estatísticas.
3. Teste em tema claro e escuro (os ícones via `<picture>` se adaptam automaticamente).
4. Confira em um celular (ou reduzindo a janela do navegador) para garantir responsividade.
5. Verifique se nenhum caractere quebrado (`_`, `{`, `}`) ou tag HTML aparece como texto.
6. Caso uma imagem externa falhe, teste a URL no navegador; se o serviço estiver fora do ar, troque por alternativa confiável (veja a seção de estatísticas).

## Como fixar os melhores repositórios

No perfil do GitHub (não é possível automatizar), fixe os projetos mais relevantes para recrutadores. Prioridade sugerida:

1. InfoHub AI
2. ForumHub
3. Literalura
4. Dev Burguer API
5. Med.Voll API
6. CRUD React + Node (ou outro projeto Full Stack relevante)

## Como manter a identidade visual

- **Cores:** azul como cor principal (`#1f6feb`, `#58a6ff`), tons escuros e branco para contraste.
- **Consistência:** banner, badges, títulos e estatísticas devem conversar entre si.
- **Equilíbrio:** ícones grandes para tecnologias principais; badges pequenos para complementares.
- **Evite:** excesso de GIFs, cores demais, emojis em todas as linhas, animações piscando, elementos infantis, seções repetidas e aparência de template genérico.
- **Centralização:** apenas cabeçalho, estatísticas e contato são centralizados; o restante em texto corrido para boa leitura.

## Informações que nunca devem ser inventadas

- Experiências profissionais (empresas, cargos, datas).
- Certificações e cursos que não existem.
- Projetos, métricas, tecnologias ou resultados falsos.
- Links de repositórios ou demonstrações que não existem.
- Nível de domínio (introdutório nunca deve virar avançado).

## Como criar commits para futuras atualizações

- Faça `git add` apenas dos arquivos alterados.
- Use mensagens claras e no padrão convencional (`feat:`, `fix:`, `docs:`, `chore:`).
- Separe mudanças de assuntos diferentes em commits diferentes.
- Exemplo de fluxo:

```bash
git status
git add README.md
git commit -m "feat: update featured projects"
git push
```

> Antes de commitar, revise o `git diff` e confira que nada fora do escopo entrou no commit. Não use `git push --force` nem `git reset --hard`.
