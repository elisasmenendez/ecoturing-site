# CLAUDE.md — ecoturing-site

Site estático da EcoTuring, hospedado via **GitHub Pages** em `www.ecoturing.com`.
Repositório: `elisasmenendez/ecoturing-site` (branch `main`).

---

## Decisões técnicas

### Imagens de realidade virtual são enviadas pelo GitHub, não pelo terminal
As imagens `.jpg`/`.png` das pastas `virtual-reality/caatinga/` e
`virtual-reality/mata_atlantica/` são grandes e enviadas **diretamente pela interface web
do GitHub**. Ficam sincronizadas normalmente (local e remote).

`virtual-reality/.gitignore` ignora `*.jpg`, `*.jpeg`, `*.png`, `*.webp` para evitar
commits acidentais de imagens novas pelo terminal.

> **Atenção:** nunca rodar `git add virtual-reality/` nem `git add .` — isso poderia
> remover do remote imagens que existem lá mas não localmente. Sempre fazer `git add`
> só no arquivo específico editado (ex: `git add virtual-reality/caatinga/novo.html`).

### Links de trilha (`/trilha/<slug>`) vão para o Vercel pelo 404.html
Os QR codes apontam para `www.ecoturing.com/trilha/<slug>`. Não existe pasta `trilha/`:
o `404.html` reconhece esse caminho e redireciona (JavaScript) para a página pública
da trilha em `https://ecoturing.vercel.app/trilha/<slug>` (projeto `ecoturing-web`).
Qualquer outro caminho inexistente mostra a página 404 normal.
GitHub Pages não faz redirecionamento no servidor, então prévias de link (WhatsApp)
só aparecem compartilhando o endereço do Vercel.

### Android App Links: `.well-known/assetlinks.json`
O app abre direto os links `https://www.ecoturing.com/trilha/...` se este arquivo
listar o SHA-256 da chave que assinou o app instalado. Tem a chave de assinatura do
Play (Play Console → Protegido com o Google Play → Assinatura de apps) e a chave de
debug do computador de desenvolvimento. O `.nojekyll` é obrigatório: sem ele o GitHub Pages ignora
pastas que começam com ponto e o arquivo não é publicado.

---

## Convenções

- **Cores e fonte:** variáveis do `:root` em `style.css`, a mesma paleta do app e do
  sistema web. Sem degradês, um único verde (`#7BE495`), fonte Roboto.
- **Commits granulares:** commitar só o que foi alterado. Nunca incluir `.DS_Store`,
  imagens de VR ou arquivos não relacionados à mudança.
- **Mensagens de commit em português**, descritivas.
- **Deploy automático** pelo GitHub Pages ao fazer push em `main` — aguardar alguns
  minutos para a URL refletir a mudança.

---

## Estrutura relevante

```
404.html                   ← 404 normal + redirecionamento de /trilha/<slug> para o Vercel
.well-known/assetlinks.json ← verificação dos Android App Links
.nojekyll                  ← publica pastas com ponto (.well-known)
virtual-reality/
  .gitignore               ← protege contra commits acidentais de imagens novas
  caatinga/                ← HTMLs e imagens (sincronizados local e remote)
  mata_atlantica/          ← idem
publications/
download/
privacy-policy/
```

---

## Tarefas pendentes

- Nenhuma pendente registrada no momento.

## Problemas conhecidos

- Nenhum no momento.
