# Sincro • Deep Link para Power Apps (GitHub Pages)

Este repositório publica uma página estática que abre aplicativos do **Power Apps Mobile** via `ms-apps://`.
Você pode usar **um HTML genérico** com parâmetro `?link=` ou **um HTML por cliente**.

## Publicar no GitHub Pages
1. Crie um repositório público (ex.: `sincro-open-powerapps`).
2. Faça upload destes arquivos (`index.html`, `cliente-exemplo.html`, `README.md`) na branch `main`.
3. No repositório → **Settings → Pages → Build and deployment**:  
   - Source: **Deploy from a branch**  
   - Branch: **main** | Folder: **/(root)**  
4. O site ficará disponível em `https://<seu-usuario>.github.io/<nome-do-repo>/`.

## Usar a página genérica (`index.html`)
Passe o link do Power Apps (ms-apps://...) **codificado** na URL:
```
https://<seu-usuario>.github.io/<nome-do-repo>/?link=ms-apps%3A%2F%2Fapps.powerapps.com%2Fplay%2F...
```
Para codificar, use `encodeURIComponent` ou qualquer encoder online.

## Página fixa por cliente (`cliente-exemplo.html`)
Duplique esse arquivo para `cliente-nome.html` e troque o `href="ms-apps://..."` pelo link do cliente.
Depois compartilhe:
```
https://<seu-usuario>.github.io/<nome-do-repo>/cliente-nome.html
```

## Dicas
- Se o usuário abrir dentro do WhatsApp/Gmail, peça para **Abrir no navegador (Chrome/Safari)** antes de clicar.
- Se o app não estiver instalado, o botão **Instalar Power Apps** do `index.html` envia para a loja.
