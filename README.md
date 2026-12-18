# Portfólio · versão arquivada em Next.js

O projeto está compactado em `zack-portfolio-updated.zip`. A raiz do Next.js fica em `proj/` dentro do arquivo. Use PowerShell, Node.js e npm.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```powershell
Expand-Archive -LiteralPath ./zack-portfolio-updated.zip -DestinationPath ./local
Set-Location ./local/proj
npm install
npm run dev
```

## Notas de desenvolvimento

Confira o endereço informado pelo Next.js. Os componentes de abertura, formação e contato ficam em `components/`. Em outro terminal na pasta extraída, execute `npm run build` para validar a compilação.

O Git acompanha o ZIP. Antes de publicar uma revisão, confira se a cópia inclui apenas o código e os recursos necessários. Deixe de fora credenciais, dependências e a saída de compilação.
