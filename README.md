# Portfolio · Archived Next.js edition

The project lives in `proj/` inside `zack-portfolio-updated.zip`. Use PowerShell for extraction. Use Node.js and npm. Open the URL printed by the development server.

## Terminal

Run these commands from the repository root.

```powershell
Expand-Archive -LiteralPath ./zack-portfolio-updated.zip -DestinationPath ./local
Set-Location ./local/proj
npm install
npm run dev
```

## Development notes

The hero, education and contact components live in `components/`. In another terminal, run `npm run build` from the extracted project directory.

Git tracks the ZIP. Before publishing an update, check its contents. Exclude credentials, installed dependencies and build output.
