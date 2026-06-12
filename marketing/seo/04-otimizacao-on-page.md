# Otimização on-page — Dra. Débora Cavalcanti

> Gerado pelo `/seo` em 12/06/2026. **Adaptado:** a Débora não tem site próprio —
> a vitrine digital dela hoje é o Instagram. Parte 1 otimiza o perfil do IG
> (o "on-page" real de agora). Parte 2 deixa pronto o plano de landing page
> pra quando fizer sentido.

---

## Parte 1 — Perfil do Instagram como página de busca

O Instagram é buscável (dentro do app E no Google). Os campos funcionam como meta tags:

### Campo NOME (não o @) — o "title" do perfil

Hoje: provavelmente só "Débora Cavalcanti".
**Recomendado:** `Débora Cavalcanti | Estética Avançada Teresina`

Esse campo é indexado na busca do Instagram — quem busca "estética Teresina"
no app encontra perfis com isso no nome. É a mudança nº 1, custo zero.

### Bio — a "meta description"

Estrutura recomendada (4 linhas):

```
✨ Estética avançada com embasamento científico
📍 Clínica Life — Teresina, PI
💆‍♀️ Ultraformer MPT • Volnewmer • [procedimento 3]
👇 Agende sua avaliação
[link]
```

Regras:
- "Teresina" SEMPRE na bio (busca local)
- Nomes das tecnologias por extenso (são buscados!)
- CTA + link na última linha

### Link da bio

Hoje: provavelmente WhatsApp direto ou nada.
**Recomendado:** link de WhatsApp com mensagem pré-preenchida:
`https://wa.me/55869XXXXXXXX?texto=Olá! Vi seu Instagram e quero agendar uma avaliação`
(ou um agregador tipo linktr.ee se precisar de múltiplos links — mas 1 link direto converte mais)

### Destaques (funcionam como "páginas de serviço")

Criar um destaque por procedimento, com capa no padrão preto/dourado:
- [ ] Ultraformer
- [ ] Volnewmer
- [ ] Resultados (antes/depois)
- [ ] Quem sou
- [ ] Como agendar
- [ ] Depoimentos

### SEO em cada post (vale pra todos os posts daqui pra frente)

- **Legenda:** primeira frase com o termo de busca ("flacidez no rosto", "lifting sem cirurgia") — o Instagram indexa legendas
- **Alt text:** preencher manualmente (Configurações avançadas > Escrever texto alternativo) com descrição + termo
- **Localização:** marcar Teresina ou a clínica em TODO post
- **Hashtags:** 3-5 relevantes bastam (#esteticateresina #harmonizacaofacial #ultraformer #teresina) — hashtag não cresce conta, mas ajuda indexação

---

## Parte 2 — Landing page futura (quando fizer sentido)

Quando o volume de leads justificar, uma página única `dradeboracavalcanti.com.br` resolve. Plano pronto:

### Mapeamento keyword → página

| Página/seção | Keyword principal | Title (≤60c) | Meta description (≤160c) |
|---|---|---|---|
| Home | estética avançada Teresina | Dra. Débora Cavalcanti — Estética Avançada em Teresina | Estética avançada com embasamento científico em Teresina. Ultraformer MPT, Volnewmer e tratamentos de flacidez. Agende sua avaliação. |
| Seção Ultraformer | ultraformer Teresina | Ultraformer MPT em Teresina \| Dra. Débora Cavalcanti | Lifting sem cirurgia com Ultraformer MPT em Teresina. Resultados visíveis já nas primeiras sessões, sem tempo de recuperação. |
| Seção Volnewmer | volnewmer Teresina | Volnewmer em Teresina \| Radiofrequência monopolar | A clínica Life é uma das primeiras do Piauí com o Volnewmer. Menos flacidez, mais colágeno, efeito lifting sem cirurgia. |
| Seção FAQ | dúvidas (informacional) | — (mesma página) | — |

### Schema markup (JSON-LD, pronto pra copiar quando a página existir)

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://dradeboracavalcanti.com.br",
  "name": "Dra. Débora Cavalcanti — Estética Avançada",
  "description": "Estética e estética avançada em Teresina-PI com embasamento científico. Ultraformer MPT, Volnewmer e tratamentos de flacidez.",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[ENDEREÇO DA CLÍNICA LIFE]",
    "addressLocality": "Teresina",
    "addressRegion": "PI",
    "addressCountry": "BR"
  },
  "telephone": "[TELEFONE]",
  "url": "https://dradeboracavalcanti.com.br",
  "sameAs": ["https://www.instagram.com/dradeboracavalcanti/"],
  "priceRange": "$$$"
}
```

### Checklist técnico (pra quando construir)

- [ ] URL amigável e domínio próprio com o nome dela
- [ ] Alt text em todas as imagens
- [ ] Mobile-first (o público vem do Instagram = 100% celular)
- [ ] Velocidade: imagens WebP, sem builder pesado
- [ ] Sitemap.xml + robots.txt + canonical
- [ ] Open Graph (preview bonito quando compartilharem o link)
- [ ] FAQ schema (perguntas do arquivo 08-geo)
- [ ] Botão WhatsApp fixo
