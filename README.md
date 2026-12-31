# Até um novo começo... — Surpresa de Ano Novo

Um site-experiência em página única, feito para a Rayane: céu estrelado, contagem regressiva para o Ano Novo (horário de Brasília), envelope interativo, carta com texto revelado suavemente, fotos de fundo e música de piano instrumental gerada ao vivo.

## Arquivos

- `index.html` — o site completo (HTML, CSS, JavaScript e a carta).
- `fotos.js` — lista opcional de fotos (por padrão, vazia).
- `fotos/` — pasta onde você coloca as fotos do casal.

## Como testar agora

Abra `index.html` no navegador. Para ver a surpresa sem esperar a meia-noite, use os atalhos:

- `index.html?preview=1` — mostra a contagem zerada e leva ao envelope.
- `index.html?carta=1` — abre a carta diretamente.

Esses parâmetros são só para teste; o link normal que ela vai receber não precisa de nada disso.

## Fotos do casal

Nenhuma foto foi anexada nesta conversa, então o slide ainda está vazio (o céu continua estrelado normalmente). Para adicionar:

1. Coloque as fotos na pasta `fotos/` com os nomes:
   `foto-01.jpg`, `foto-02.jpg`, `foto-03.jpg`, ... (até 40)
2. Também funciona com `.jpeg`, `.png` e `.webp` (mesma numeração).
3. As fotos aparecem automaticamente, uma de cada vez, atrás da carta, com desfoque leve e sem recortar ou distorcer a imagem.

Se preferir nomes personalizados, edite `fotos.js`:

```js
window.FOTOS = [
  "fotos/nosso-primeiro-encontro.jpg",
  "fotos/viagem.jpg"
];
```

## Música

A música de piano é gerada em tempo real pelo próprio navegador (sem arquivo de áudio), começa no primeiro toque/clique da visitante e tem volume inicial baixo. O botão discreto no canto superior direito ativa/pausa e o controle ao lado regula o volume.

## Contagem regressiva

Está configurada para **1º de janeiro de 2027, 00:00, horário de Brasília (UTC-3)**. Para mudar o ano, edite a linha no início do script em `index.html`:

```js
const NEW_YEAR_ISO = '2027-01-01T00:00:00-03:00';
```

Quando faltar menos de um dia, os dias somem e ficam apenas horas : minutos : segundos. Ao chegar a zero, o contador se dissolve e o envelope surge no canto inferior direito.

## Publicar no GitHub Pages (github.io)

O site já está pronto para o GitHub Pages: todos os caminhos são relativos, então funciona tanto em `usuario.github.io` quanto em `usuario.github.io/nome-do-repositorio/`.

1. Crie um repositório **público** no GitHub (ex.: `surpresa-ano-novo`). Em repositório privado, o Pages exige plano pago.
2. Na página do repositório, clique em **Add file → Upload files**.
3. Arraste **o conteúdo** da pasta (ou o zip descompactado): `index.html`, `fotos.js`, `.nojekyll`, `README.md` e a pasta `fotos/`. Confirme em **Commit changes**.
   - Importante: os nomes devem ficar na raiz do repositório (`index.html` na raiz, não dentro de outra subpasta).
   - A pasta `fotos/` pode ir junto no arraste; se o navegador não aceitar, use **Add file → Create new file** e digite `fotos/foto-01.jpg` (ou crie a pasta pelo botão **Add file → Upload files** dentro dela).
4. Vá em **Settings → Pages**.
5. Em **Build and deployment**, selecione **Source: Deploy from a branch**, branch **main** e pasta **/(root)**. Clique em **Save**.
6. Aguarde cerca de 1–2 minutos. O link aparece no topo da própria página de Pages:
   `https://SEU-USUARIO.github.io/surpresa-ano-novo/`

Pronto: esse é o link para enviar a ela.

### Dicas para o GitHub Pages

- **Fotos:** depois de publicar, para adicionar fotos é só subir os arquivos em `fotos/` com os nomes `foto-01.jpg`, `foto-02.jpg`... (o GitHub Pages diferencia maiúsculas de minúsculas; use exatamente minúsculas).
- **Atualizações:** cada commit na branch `main` republica o site em cerca de 1 minuto. Pode ser preciso recarregar com cache limpo (Ctrl+F5).
- **Link de teste:** `https://SEU-USUARIO.github.io/surpresa-ano-novo/?preview=1` mostra o envelope; `?carta=1` abre a carta.
- **Não precisa de build:** é só HTML/CSS/JS estático. O arquivo `.nojekyll` evita que o GitHub processe o site com Jekyll e acelere a publicação.
- **Música e fontes:** a música é gerada pelo navegador e as fontes vêm do Google Fonts; nada precisa ser instalado no repositório.

### Alternativas

- **Netlify Drop** — arraste a pasta para https://app.netlify.com/drop.
- **Vercel** — importe a pasta como projeto estático.

Mantenha `index.html`, `fotos.js` e a pasta `fotos/` juntos no mesmo diretório.
