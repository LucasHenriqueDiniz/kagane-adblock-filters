# Kagane Adblock Filters

Filtros para bloquear anúncios, pop-unders e overlays que roubam clique no [kagane.to](https://kagane.to).
Compatível com Brave Shields, uBlock Origin e AdGuard.

> Filter list to block ads, pop-unders and click-hijacking overlays on kagane.to.
> Works with Brave Shields, uBlock Origin and AdGuard.

## Instalação

### Brave

1. Abra `brave://settings/shields/filters`
2. Em **Add custom filter lists**, cole a URL abaixo e clique em **Add**:

```
https://raw.githubusercontent.com/LucasHenriqueDiniz/kagane-adblock-filters/main/kagane.txt
```

3. Recarregue a página com `Ctrl+Shift+R`

O Brave atualiza listas externas aproximadamente uma vez por dia. Para forçar,
clique no ícone de atualizar ao lado da lista.

### uBlock Origin

Dashboard → **Filter lists** → **Import…** → cole a mesma URL → **Apply changes**.

### AdGuard

Settings → **Filters** → **Custom** → **Add filter** → cole a mesma URL.

## O que cada seção faz

| Seção | Alvo |
|---|---|
| 1. Popups | Bloqueia `window.open` a partir do domínio e as redes que disparam pop-under (`acscdn.com`, `adexchangerapid.com`) |
| 2. Scripts de terceiros | Regra ampla `*$script,third-party` mais bloqueios com `important` para redes que insistem |
| 3. Iframes e imagens | Requests que a regra `$script` não alcança (`bid.onclckbn.net`, `ad.a-ads.com`, `imp9.pubadx.one`) |
| 4. Overlays inline | Elementos criados por script inline, sem request de rede — em especial `#dontfoid`, um `div` fixo de 1500×925 com `z-index: 2147483647` que captura todos os cliques da página |
| 5. Espaços de anúncio | Os slots do leitor (`.reader-ad-stack`, `[data-ad-type]` e similares) |

## Observações

- A regra `*$script,third-party,domain=kagane.to` é agressiva. Os chunks do Next.js
  são first-party, então a leitura não quebra — mas se comentários ou login pararem
  de funcionar, é o primeiro suspeito.
- Os seletores usam atributos genéricos (`[data-ad-type]`, `[data-ad-provider]`)
  de propósito: continuam funcionando quando o site troca de rede de anúncios.
- O Kagane é gratuito e se sustenta com anúncios. Se o site te for útil,
  considere [apoiar o projeto](https://kagane.to/donations) — apoiadores leem sem
  anúncios de forma oficial.

## Contribuindo

Achou um anúncio que passou? Abra uma issue com o HTML do elemento
(DevTools → botão direito no elemento → *Copy* → *Copy outerHTML*).

## Licença

Domínio público — use como quiser.
