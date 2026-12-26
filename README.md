# METRIA — Registro Técnico de Campo

App de registro técnico com fotos, croqui, cotas, áreas e ângulos. Funciona no navegador e pode ser instalado no celular como app (PWA). Os dados ficam salvos no próprio aparelho.

## Arquivos (todos na raiz do repositório)

- `index.html`: o app inteiro
- `sw.js`: service worker (funcionamento offline e aviso de nova versão)
- `manifest.webmanifest`: nome, cores e ícones para instalação
- `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`: ícones

## Publicar no GitHub Pages

1. Envie todos os arquivos acima para a raiz do repositório.
2. Em Settings → Pages, escolha a branch principal e a pasta `/ (root)`.
3. Acesse `https://adaurialves.github.io/Metria-Alves/`.

## Instalar no celular

Abra o endereço publicado no Chrome (Android) ou no Safari (iPhone). No Android, toque em "Instalar app" ou em ⋮ → "Adicionar à tela inicial". No iPhone, toque em Compartilhar → "Adicionar à Tela de Início".

## Atualizar uma versão

Sempre que mudar algum arquivo, aumente o número da versão em `sw.js` (por exemplo, `metria-v14` para `metria-v15`). Assim o celular baixa a versão nova e mostra o aviso "Nova versão disponível".

## Backup

Os dados ficam só no aparelho. Exporte um backup de vez em quando em Ajuda → Backup.
