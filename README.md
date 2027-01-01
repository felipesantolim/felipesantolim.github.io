# felipesantolim.github.io

Portfólio pessoal de **Felipe Santolim**, publicado pelo GitHub Pages em https://felipesantolim.github.io.

A página inicial é o portfólio de jogos e apps. Aqui também ficam as páginas públicas que as lojas e o AdMob pedem para cada jogo e app: políticas de privacidade (em português e inglês) e o arquivo `app-ads.txt`.

## Jogos e apps

| Jogo | Plataformas | Política de privacidade |
| --- | --- | --- |
| Ridge Hop | Android, iPhone, iPad e Mac | [ridgehop/privacy.html](https://felipesantolim.github.io/ridgehop/privacy.html) |
| Neon Brawl | Android e iPhone | [neonbrawl/privacy.html](https://felipesantolim.github.io/neonbrawl/privacy.html) |
| Void Raiders | iPhone e Android | [voidraiders/privacy.html](https://felipesantolim.github.io/voidraiders/privacy.html) |
| Slice Breaker | iPhone | [slicebreaker/privacy.html](https://felipesantolim.github.io/slicebreaker/privacy.html) |
| Gladiator Match: Puzzle RPG | iPhone e iPad | [gladiatormatch/privacy.html](https://felipesantolim.github.io/gladiatormatch/privacy.html) |
| Grimgate: Tower Defense | iPhone e iPad | [grimgate/privacy.html](https://felipesantolim.github.io/grimgate/privacy.html) |
| Snoot Loot: Sort Puzzle | iPhone e iPad | [snootloot/privacy.html](https://felipesantolim.github.io/snootloot/privacy.html) |

## Estrutura

```
index.html              portfólio em português
en/index.html           portfólio em inglês (mude os textos nos dois)
style.css               estilo das duas páginas
img/                    ícones e telas usados no portfólio
app-ads.txt             vendedores autorizados de anúncios (AdMob), vale para todos os apps
ridgehop/privacy.html   política de privacidade do Ridge Hop
neonbrawl/privacy.html  política de privacidade do Neon Brawl
voidraiders/privacy.html política de privacidade do Void Raiders
slicebreaker/privacy.html política de privacidade do Slice Breaker
gladiatormatch/privacy.html política de privacidade do Gladiator Match
grimgate/privacy.html   política de privacidade do Grimgate
snootloot/privacy.html  política de privacidade do Snoot Loot
```

## Como adicionar um jogo novo

1. Crie uma pasta com o nome do jogo em minúsculas, sem espaços (ex.: `meujogo/`).
2. Copie uma `privacy.html` existente para a pasta e ajuste nome, data de vigência, dados salvos, anúncios, compras e serviços usados (PT e EN).
3. No `index.html` e no `en/index.html`: um ícone na lista `.tiles` da primeira tela, um painel `.game` em `.games` e o link da política no rodapé. A primeira tela copia o texto e as telas do painel.
   - Telas deitadas: classe `wide` (painel inteiro), com `data-art` (qual tela vai para o fundo, a partir de 0), `data-pos` (enquadramento) e `data-zoom` (altura e deslocamento da arte).
   - Telas em pé: classe `half tall` (meio painel).
   - No `style.css`, as cores do jogo: `--tone` (fundo da primeira tela), `--bg`, `--fg`, `--ac` e `--on`.
   - Jogos já lançados vêm antes dos "em breve".
4. Use o endereço `https://felipesantolim.github.io/<pasta>/privacy.html` na App Store Connect, no Google Play Console e no AdMob (Privacidade e mensagens).
5. Atualize a tabela deste README.

O `app-ads.txt` não muda por jogo: ele identifica a conta de editor do AdMob (`pub-6029284213589341`). Basta que o site do desenvolvedor informado nas lojas seja `https://felipesantolim.github.io`.

## Skydebt em destaque

O jogo em desenvolvimento abre a primeira tela e tem a seção `#skydebt` logo abaixo: um player grande e uma linha do tempo com miniaturas. Tocar em uma miniatura troca o vídeo; sem toque, as etapas passam sozinhas.

Para acrescentar uma etapa:

1. Corte um trecho de uns 6 segundos, sem som, em 1280 x 720:
   `ffmpeg -ss INICIO -t 6 -i video.mp4 -an -vf scale=1280:720 -r 30 -c:v libx264 -crf 29 -pix_fmt yuv420p -movflags +faststart img/skydebt-8.mp4`
2. Salve um quadro de 640 x 360 como capa em `img/skydebt-8.jpg`.
3. Copie o último `<li>` de `.stages` no `index.html` e no `en/index.html`. O texto "Agora" e o `aria-current` ficam só na etapa mais recente, a mesma que está no `<video>`.

Ao mudar o `style.css`, aumente o número em `style.css?v=4` nas duas páginas. Sem isso, quem já visitou o site vê a página nova com o estilo antigo.

## Contato

[felipe.santolim@gmail.com](mailto:felipe.santolim@gmail.com)
