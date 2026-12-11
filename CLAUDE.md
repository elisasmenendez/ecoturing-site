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

### Páginas de trilha como redirecionamentos simples
Cada QR code de trilha aponta para uma URL do site (`/trilha/<id>/`) que redireciona
para o app na Play Store (ou para a página da trilha quando ela existir).
Padrão: `trilha/<id>/index.html` com `<meta http-equiv="refresh">` + `location.replace()`.

---

## Convenções

- **Commits granulares:** commitar só o que foi alterado. Nunca incluir `.DS_Store`,
  imagens de VR ou arquivos não relacionados à mudança.
- **Mensagens de commit em português**, descritivas.
- **Deploy automático** pelo GitHub Pages ao fazer push em `main` — aguardar alguns
  minutos para a URL refletir a mudança.

---

## Estrutura relevante

```
trilha/
  <id>/index.html          ← redirecionamento para o app (QR code)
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

- [ ] Criar páginas públicas de cada trilha (atualmente todas redirecionam para a Play Store)
- [ ] Adicionar novas trilhas em `trilha/` conforme QR codes forem gerados

## Problemas conhecidos

- Nenhum no momento.
