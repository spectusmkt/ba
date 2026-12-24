# Ballet para Mulheres — página de vendas

Página estática (HTML + CSS + um pouco de JS, sem build).

- `index.html` — página principal: VSL do VTurb no topo, página aberta (antes da VSL, a página principal não tinha vídeo de vendas; a versão antiga está no histórico do git)
- `desconto/` — versão de remarketing a R$ 197
- `especial/` — versão de remarketing a R$ 247 (âncora R$ 597), com faixa de desconto rolando no topo
- `vsl/` — versão com a VSL (VTurb) no topo; página fechada até o pitch (ajuste `SEGUNDOS_PITCH` no fim do arquivo; `?abrir=1` mostra tudo)
- `vsl-aberta/` — mesma página da `/vsl`, mas aberta desde o início (sem esperar o pitch)
- `assets/` — imagens e vídeos usados na página

Para publicar, basta enviar `index.html` e a pasta `assets/` para qualquer hospedagem estática
(Vercel, Netlify, GitHub Pages, Hostinger etc.).

Links importantes dentro da página:
- Checkout Hotmart: `https://pay.hotmart.com/A106662648N?off=f3mge47q`
- Checkout `/especial`: `https://pay.hotmart.com/A106662648N?off=iovcrsa4`
- WhatsApp: `https://wa.me/5545999047519`
