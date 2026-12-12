# MusicBox

MusicBox e um catalogo musical responsivo feito com Vue 3, Vite e JavaScript. O projeto demonstra componentes reutilizaveis, Composition API (`ref` e `computed`), busca instantanea, filtro por genero e uma colecao de favoritos em memoria. Nao ha backend nem reproducao de audio.

## Requisitos

- Node.js 18 ou superior
- npm

## Criar o projeto do zero com Vite

Para criar uma nova copia usando o assistente oficial do Vite:

```bash
npm create vite@latest musicbox -- --template vue
cd musicbox
```

Em seguida, substitua os arquivos gerados pelos arquivos deste projeto. O template Vue do Vite usa JavaScript por padrao; nao escolha TypeScript.

## Instalar e executar

Na pasta do projeto, instale as dependencias e inicie o servidor local:

```bash
npm install
npm run dev
```

Abra no navegador o endereco exibido pelo Vite (normalmente `http://localhost:5173`). Para verificar a versao de producao:

```bash
npm run build
npm run preview
```

## Estrutura

```text
src/
  components/
    GenreFilter.vue
    Header.vue
    MusicCard.vue
    MusicList.vue
    SearchBar.vue
    Sidebar.vue
  data/
    songs.js
  App.vue
  main.js
  style.css
index.html
vite.config.js
```

## Funcionalidades

- Inicio com selecoes populares e musicas adicionadas recentemente.
- Catalogo de 12 faixas com capa, artista, genero, album, ano e duracao.
- Busca em tempo real por titulo ou artista.
- Filtro por Pop, Rock, Rap, Eletronica, Sertanejo e MPB.
- Favoritos que podem ser adicionados e removidos; a lista vazia tem uma mensagem orientativa.
- Navegacao sem Vue Router, usando estado reativo do Vue.
- Layout responsivo com navegacao inferior em telas pequenas.

As capas e a fonte sao carregadas de servicos externos (Unsplash e Google Fonts), portanto precisam de conexao com a internet para aparecer corretamente. As musicas e favoritos ficam no estado do navegador e nao sao salvos entre recargas.

## Publicar no GitHub

1. Crie um repositorio vazio no GitHub, sem adicionar README ou outros arquivos iniciais.
2. Na pasta do projeto, inicialize o Git e registre os arquivos:

```bash
git init
git add .
git commit -m "Cria projeto MusicBox com Vue e Vite"
```

3. Configure a URL do repositorio remoto e envie a branch principal:

```bash
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/musicbox.git
git push -u origin main
```

Para publicar tambem uma demonstracao, habilite GitHub Pages nas configuracoes do repositorio ou utilize um servico de hospedagem compativel com projetos Vite. O comando `npm run build` gera os arquivos estaticos na pasta `dist`.
