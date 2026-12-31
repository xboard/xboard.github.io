---
layout: post
title: "[Teste] Um guia prático de Jekyll 3.9: do primeiro arquivo ao site publicado"
date: 2026-12-31 16:00:00
tags:
  - teste
  - jekyll
  - desenvolvimento
mathjax: true
---

Jekyll transforma arquivos de texto em um site estático: você escreve conteúdo em Markdown, organiza páginas e modelos em arquivos, e o gerador produz HTML, CSS e outros recursos prontos para publicar. Não há servidor de aplicação para manter nem banco de dados para consultar a cada visita. O resultado pode ser hospedado em serviços simples, incluindo o GitHub Pages.

Este artigo é também um post de teste para exercitar o tema: tem títulos em vários níveis, listas, tabelas, citações, links, código, imagem, nota de rodapé e uma equação. Os exemplos e as observações de compatibilidade correspondem à configuração deste site: **Jekyll 3.9.0**, instalado pelo conjunto de dependências **GitHub Pages 209**, com **CommonMarkGhPages** como renderizador Markdown.

> **Resumo rápido:** escreva em `_posts/`, coloque metadados YAML entre os delimitadores `---`, use `bundle exec jekyll serve` para conferir localmente e publique no GitHub para disparar o build do Pages.

## 1. Como o Jekyll monta um site

Um site Jekyll combina conteúdo, dados e modelos. Em termos simplificados, cada arquivo de entrada passa por uma sequência de etapas:

1. O Jekyll lê a configuração e descobre os arquivos que não foram excluídos.
2. O front matter informa metadados como título, data e layout.
3. O Liquid processa variáveis, condicionais e includes.
4. O renderizador converte Markdown em HTML.
5. Os layouts envolvem o conteúdo e o resultado é escrito no diretório de saída.

O diretório `_site/` é o produto do build, não o lugar para editar o conteúdo. Ele pode ser apagado e recriado: a fonte de verdade são os arquivos do repositório.

### Pastas e arquivos mais comuns

| Caminho | Para que serve | Exemplo |
| --- | --- | --- |
| `_config.yml` | Configura o site, os plugins e os padrões | `permalink: /:title` |
| `_posts/` | Posts publicados, com data no nome do arquivo | `2026-12-31-guia.md` |
| `_drafts/` | Rascunhos sem data de publicação | `ideia.md` |
| `_layouts/` | Estruturas que envolvem páginas e posts | `post.html` |
| `_includes/` | Trechos reutilizáveis de HTML ou Liquid | `share-page.html` |
| `assets/` e `css/` | Imagens, scripts, folhas de estilo e outros arquivos | `assets/diagrama.png` |
| `_site/` | Saída gerada por `jekyll build` | HTML pronto para servir |

Pastas que começam com `_` normalmente são tratadas como áreas especiais do Jekyll. Arquivos e diretórios não reconhecidos como conteúdo podem ser copiados sem processamento; a configuração e o front matter determinam quando isso acontece.

## 2. Instalação e execução local

Este repositório declara suas dependências no `Gemfile`. A maneira mais previsível de trabalhar é instalar as versões registradas no `Gemfile.lock` e chamar as ferramentas por meio do Bundler:

```bash
bundle install
bundle exec jekyll serve --livereload
```

O servidor local costuma ficar disponível em `http://127.0.0.1:4000`. `--livereload` atualiza a página quando arquivos mudam. Para gerar os arquivos uma única vez, sem iniciar o servidor:

```bash
bundle exec jekyll build
```

Uma instalação global com `gem install jekyll` pode ser útil para experimentar, mas não garante a mesma versão usada pelo projeto. Já `bundle exec` usa o conjunto de gems resolvido para este repositório. Isso é especialmente importante no Jekyll 3.9, em que opções, plugins e dependências podem diferir das instruções escritas para versões mais recentes.

### O que significa “GitHub Pages 209”?

No `Gemfile`, a dependência principal é `github-pages`, limitada à série `~> 209`. O `Gemfile.lock` registra que esse conjunto inclui `jekyll (= 3.9.0)`, além de versões específicas dos plugins compatíveis com o Pages. Portanto, **209 não é a versão do Jekyll**: é a versão do pacote de dependências do GitHub Pages usada pelo projeto.

Quando atualizar dependências, revise o diff do lockfile e teste o build local antes de publicar. Não misture, sem necessidade, gems globais, versões soltas e o conjunto travado pelo Bundler; isso pode fazer um site funcionar na sua máquina e falhar no ambiente de publicação.

## 3. Criando um post com front matter

Posts ficam em `_posts/`. O nome começa com uma data no formato `AAAA-MM-DD`, seguida de um identificador legível. O título exibido pode ser diferente do texto do arquivo:

```text
_posts/2026-12-31-meu-primeiro-guia.md
```

No início do arquivo, o front matter YAML define os metadados:

```yaml
---
layout: post
title: "Meu primeiro guia"
date: 2026-12-31 16:00:00
tags:
  - jekyll
  - notas
---
```

As linhas `---` são delimitadores obrigatórios para que o Jekyll reconheça o bloco. YAML depende de indentação: use espaços, não tabulações, e mantenha os valores de texto entre aspas quando houver pontuação que possa ser interpretada de outra forma.

O campo `layout` aponta para `_layouts/post.html`. Neste site, esse layout mostra título, data e tags, renderiza o corpo do post e acrescenta os controles de compartilhamento. A configuração `permalink: /:title` faz com que o endereço use o título amigável derivado do nome do arquivo, em vez de necessariamente incluir a estrutura padrão de data.

### Datas, rascunhos e publicação

O nome do arquivo e o campo `date` ajudam o Jekyll a ordenar e publicar posts. Em geral, um post com data futura fica fora do build normal; a opção `--future` permite incluí-lo em uma prévia local. Rascunhos em `_drafts/` também não entram no build comum, mas podem ser conferidos com:

```bash
bundle exec jekyll serve --drafts
```

Antes de publicar, confira a data e o fuso horário pretendidos. Uma data incorreta pode mudar a ordem do post ou deixá-lo fora do site até que chegue o momento previsto.

## 4. Markdown para conteúdo editorial

Este site usa `CommonMarkGhPages`, com as extensões `strikethrough`, `autolink`, `table` e `tagfilter`, além das opções `SMART` e `FOOTNOTES`. Isso permite escrever estruturas comuns sem inserir HTML manualmente:

- **Ênfase:** texto em *itálico*, **negrito** ou ~~riscado~~.
- **Código curto:** use `jekyll serve` dentro de uma frase.
- **Link:** consulte a [documentação do Jekyll](https://jekyllrb.com/docs/).
- **Lista ordenada:**
  1. Crie um arquivo.
  2. Adicione o front matter.
  3. Gere o site.
- **Lista aninhada:**
  - Conteúdo
    - Posts
    - Páginas
  - Apresentação
    - Layouts
    - Includes

Uma citação em bloco pode destacar uma regra importante:

> O diretório de saída é descartável. Se uma alteração manual desaparecer depois de um novo build, ela provavelmente foi feita no lugar errado.

E uma linha horizontal pode separar assuntos sem criar outro nível de título:

---

### Imagens e caminhos

Para conteúdo do próprio repositório, prefira uma imagem versionada junto ao site. O caminho abaixo usa um recurso que já existe neste projeto:

![Ilustração de tigre e dragão armazenada nos assets do site](/assets/tiger-dragon.webp)

Em outros sites, pode ser necessário considerar `site.baseurl` ao montar URLs. Neste repositório, `baseurl` está vazio e o site é publicado na raiz do domínio; se a publicação mudar para um subcaminho, os links absolutos devem ser revistos. Texto alternativo descritivo ajuda leitores de tela e também aparece quando a imagem não carrega.

## 5. Liquid: dados e modelos

Liquid é a linguagem de templates usada pelo Jekyll. Ela permite acessar dados do site, repetir conteúdo e incluir trechos compartilhados. Um exemplo simples para listar os posts mais recentes é:

{% raw %}
```liquid
{% for post in site.posts limit:5 %}
  <article>
    <h2><a href="{{ post.url }}">{{ post.title }}</a></h2>
    <time>{{ post.date | date: "%d/%m/%Y" }}</time>
    {{ post.excerpt }}
  </article>
{% endfor %}
```
{% endraw %}

O exemplo está dentro de um bloco `raw` para que o Liquid deste próprio post não tente executar as tags antes de elas aparecerem como exemplo. O mesmo cuidado vale ao documentar expressões como {% raw %}`{{ site.title }}`{% endraw %} em conteúdo: exemplos de Liquid podem ser processados durante o build, mesmo quando estão em um bloco de código Markdown.

Um layout costuma receber `{{ content }}` como o ponto de inserção do corpo processado. Um include pode ser chamado com parâmetros e reduz duplicação:

{% raw %}
```liquid
{% include card.html title="Um cartão" url="/um-post" %}
```
{% endraw %}

Os arquivos de include ficam em `_includes/`; layouts, em `_layouts/`. Um layout pode herdar de outro com `layout: default` no seu próprio front matter. Assim, a estrutura geral da página (cabeçalho, largura do conteúdo e rodapé) pode ser definida uma vez e reutilizada.

## 6. Configuração e conteúdo estruturado

O arquivo `_config.yml` guarda informações compartilhadas. Por exemplo:

```yaml
title: "Meu site"
url: "https://exemplo.com"
baseurl: ""
permalink: /:title
```

O objeto `site` disponibiliza valores da configuração para os templates, como `site.title`, `site.url` e `site.posts`. Metadados do arquivo atual ficam em `page`, como `page.title` e `page.tags`.

Para dados editoriais repetidos, o Jekyll 3.9 lê arquivos YAML, JSON e CSV em `_data/`. Imagine `_data/equipes.yml`:

```yaml
- nome: Plataforma
  foco: Build e publicação
- nome: Conteúdo
  foco: Revisão editorial
```

Um template pode percorrer os registros:

{% raw %}
```liquid
{% for equipe in site.data.equipes %}
  <p><strong>{{ equipe.nome }}</strong>: {{ equipe.foco }}</p>
{% endfor %}
```
{% endraw %}

Para um único post ou poucas páginas, front matter é normalmente suficiente. Dados estruturados passam a ser úteis quando a mesma coleção é usada em vários lugares ou precisa ser atualizada de forma independente do HTML.

## 7. Plugins, CommonMark e compatibilidade

O projeto habilita `jekyll-feed`, `jekyll-jupyter-notebook` e `jekyll-seo`. O primeiro gera um feed RSS; o segundo integra notebooks Jupyter; e o terceiro acrescenta metadados de SEO. O `jekyll-commonmark-ghpages` fornece o renderizador Markdown configurado.

Adicionar um plugin não é apenas instalar uma gem. Confira se ele é compatível com Jekyll 3.9.0 e com a forma como o GitHub Pages constrói este repositório. O GitHub Pages aceita um conjunto específico de plugins; outros podem funcionar localmente e não rodar no build hospedado. Se um plugin novo for indispensável, confirme primeiro qual fluxo de publicação o executará.

Recursos usados neste post vêm das extensões listadas na configuração. Por exemplo, a tabela acima depende da extensão `table`, ~~este trecho riscado~~ da extensão `strikethrough`, e a nota abaixo da opção `FOOTNOTES`:

Uma nota de rodapé permite acrescentar contexto sem interromper o parágrafo principal.[^nota]

[^nota]: O comportamento exato de detalhes de renderização pode variar conforme a versão do parser. Para este repositório, a referência é o CommonMark incluído no lockfile.

## 8. Build, publicação e depuração

Um ciclo curto e confiável de desenvolvimento pode ser feito assim:

```bash
# Instalar exatamente as dependências do lockfile
bundle install

# Conferir o site no navegador e acompanhar alterações
bundle exec jekyll serve --livereload

# Gerar os arquivos de saída
bundle exec jekyll build
```

Depois, revise o HTML gerado em `_site/` ou abra a versão local no navegador. Ao enviar as alterações para o branch configurado no GitHub Pages, o workflow do repositório executa a publicação. O badge no README mostra o estado do workflow de deploy.

Se uma página não aparecer como esperado, verifique nesta ordem:

1. **Nome do arquivo:** posts precisam do prefixo de data correto dentro de `_posts/`.
2. **Front matter:** valide os delimitadores e a sintaxe YAML.
3. **Data:** confirme se o post não está marcado como futuro.
4. **Liquid:** veja se todas as tags e blocos estão balanceados, especialmente os delimitadores `raw` e `endraw`.
5. **URL:** confira `permalink`, `baseurl` e o caminho do recurso.
6. **Dependências:** rode o comando com `bundle exec` para usar as versões do projeto.
7. **Build:** leia a mensagem completa do terminal; erros de Liquid ou YAML costumam apontar arquivo e linha.

Um aviso do build não é necessariamente uma falha, mas deve ser entendido antes de ignorado. Em particular, links de imagem, HTML embutido e mudanças de plugin merecem uma conferência no site renderizado, além de um build sem erros.

## 9. Matemática e exemplos técnicos

Este post ativa MathJax com `mathjax: true` no front matter. Isso permite escrever uma expressão inline, como $a^2 + b^2 = c^2$, ou uma equação em bloco:

$$
\text{páginas publicadas}
=
\text{arquivos de conteúdo}
\times
\text{layouts e dados aplicáveis}
$$

A equação é uma ilustração, não uma fórmula do Jekyll: o resultado real depende da configuração, dos filtros e dos arquivos presentes no projeto.

## 10. Checklist antes de publicar

- [ ] O arquivo está em `_posts/` e começa com uma data válida.
- [ ] O front matter tem `layout`, título e metadados necessários.
- [ ] Markdown, links, imagens e exemplos Liquid foram conferidos.
- [ ] O site compila com `bundle exec jekyll build`.
- [ ] A página foi revisada no navegador em largura desktop e móvel.
- [ ] O build do GitHub Pages terminou com sucesso depois do envio.

Jekyll funciona melhor quando conteúdo e apresentação têm responsabilidades claras: Markdown descreve o texto, front matter guarda metadados, Liquid conecta dados e templates, e os layouts determinam a estrutura visual. Com esse fluxo, um post novo é apenas um arquivo de texto — mas ainda pode exercitar o tema inteiro.
