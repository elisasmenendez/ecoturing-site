# CLAUDE.md — ecoturing-site

Site estático da EcoTuring, hospedado via **GitHub Pages** em `www.ecoturing.com`.
Repositório: `elisasmenendez/ecoturing-site` (branch `main`).

---

## Decisões técnicas

### Imagens de realidade virtual não são commitadas localmente
**Motivo:** as imagens `.jpg`/`.png` das pastas `virtual-reality/caatinga/` e
`virtual-reality/mata_atlantica/` são grandes. São enviadas **diretamente pelo GitHub**
(interface web), não pelo fluxo local de git.

`virtual-reality/.gitignore` ignora `*.jpg`, `*.jpeg`, `*.png`, `*.webp` para evitar
commits acidentais dessas imagens pelo terminal.

> **Atenção:** nunca rodar `git add virtual-reality/` nem `git add .` dentro da pasta
> `virtual-reality/`. Sempre fazer `git add` só no arquivo específico que foi editado.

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
  .gitignore               ← ignora imagens (*.jpg, *.png etc.)
  caatinga/                ← HTMLs locais + imagens só no remote
  mata_atlantica/          ← idem
publications/
download/
privacy-policy/
```

---

## Tarefas pendentes

- [ ] Criar páginas públicas de cada trilha (atualmente todas redirecionam para a Play Store)
- [ ] Adicionar novas trilhas em `trilha/` conforme QR codes forem gerados
- [ ] Verificar se `virtual-reality/mata_atlantica/` também precisa de `.gitignore` próprio
      (já coberta pelo `virtual-reality/.gitignore`)

## Problemas conhecidos

- As imagens de VR estão rastreadas no remote mas não existem localmente após um clone
  limpo (por causa do `.gitignore`). Se precisar delas localmente, baixar manualmente
  pelo GitHub ou rodar `git checkout -- virtual-reality/` antes de adicionar o `.gitignore`
  ao `~/.git/info/exclude` local.
