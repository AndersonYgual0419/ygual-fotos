# YGUAL FOTOS

Câmera simples para a equipe. Antes de cada foto escolhe-se **cliente**, **projeto** e **endereço**; a foto vai direto para a pasta de trabalho no Dropbox:

```
<Pasta de trabalho>/<Cliente>/<Projeto>/<AAAA-MM-DD>/<AAAA-MM-DD HHhMMmSSs - Endereço>.jpg
```

- **Painel:** fotos por data, cliente, projeto e endereço (lidas das próprias pastas do Dropbox).
- **Sem internet:** a foto fica numa fila no celular e é enviada quando o sinal volta.
- **Carimbo opcional:** cliente, endereço, data, GPS e fotógrafo gravados na imagem.
- **Instalação:** app web (PWA). iPhone: Safari → Compartilhar → Adicionar à Tela de Início. Android: Chrome → ⋮ → Instalar app.

Sem servidor: login no Dropbox por OAuth com PKCE (só a App key, sem App secret). Tudo está em `index.html`.
