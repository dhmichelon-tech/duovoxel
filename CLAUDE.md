# DuoZoo — site da coleção

Site estático (HTML/CSS puro, sem build/framework/dependências) da coleção
DuoZoo: 32 mini animais colecionáveis impressos em 3D pela DuoVoxel.
Vendidos em kits sortidos de 5, 8 e 12 unidades.

## Hospedagem e deploy
- Repositório: dhmichelon-tech/duovoxel (branch main)
- GitHub Pages, domínio custom https://duozoo.duovoxel.com.br
- DNS: CNAME no Registro.br apontando para dhmichelon-tech.github.io
- Deploy é automático a cada push na main (republica em 1-2 min)
- Após push, o cache do GitHub/navegador pode segurar a versão antiga
  por ~10 min; testar em aba anônima confirma a versão nova na hora.

## Arquivos sensíveis (NÃO quebrar)
- CNAME: contém "duozoo.duovoxel.com.br". Se sumir num commit, o domínio
  custom para de funcionar até ser recriado. Nunca remover.
- Estrutura img/bichos/: os caminhos das imagens no index.html são
  relativos (img/bichos/nome.webp). Não renomear a pasta.

## Estrutura da página (index.html — arquivo único)
- Hero: fundo ilustrado (img/duozoo-fundo.webp, cor creme #FBE9D3),
  logo DuoVoxel, wordmark DuoZoo, tagline e selo "Colecione!" (só
  visual, sem link).
- Grid da coleção: 32 cards, todos com foto real do animal (coleção
  completa, sem cards "mistério" pendentes).
- Rodapé: assinatura DuoVoxel, com link para o Instagram
  (instagram.com/duovoxel).
- Sem seção de compra: a seção de kits (#kits) foi removida em set/2026
  ("versão sem colecione"). Se voltar, os kits eram 5, 8 e 12 unidades,
  com botões apontando para o produto DuoZoo na Nuvemshop
  (https://www.duovoxel.com.br/produtos/duozoo/) com a variação
  pré-selecionada via ?variant=<id>:
    5 unidades  -> ?variant=1591945866
    8 unidades  -> ?variant=1591945867
    12 unidades -> ?variant=1591945868
  (se o produto for recriado na loja, os IDs mudam).

## Identidade visual
- Fonte: Baloo 2 (Google Fonts)
- Paleta (CSS vars em :root): creme #FBE9D3, roxo #4E2A7E, grama #6FBF44,
  rosa #EC4E8B, teal #2BB5C4, laranja #F5821F, amarelo #FFC423,
  verde #8CC63F, azul #2E9BE0
- Imagens em .webp, otimizadas e leves (site inteiro < 300 KB)

## Grid: ordem e conteúdo dos bichos
- Ordem aleatória: a ordem dos 24 cards (bichos + "Em breve") foi
  sorteada uma única vez (set/2026) e os números Nº 01-24 seguem essa
  posição no grid — não é mais ordenação por cor. A ordem fica
  estática no HTML a partir daí: ao adicionar um bicho novo, inserir
  o card em qualquer posição (ex: no lugar de um "Em breve") sem
  precisar reordenar o grid inteiro.
- Dez/2026: entraram 9 bichos novos (cavalo, pinguim, dinossauro,
  narval, tigre, galinha, aranha, abelha, águia), adicionados ao fim
  do grid (ordem sorteada entre eles) para não mudar a numeração dos
  24 originais. Em seguida o gambá saiu da coleção: a águia ocupou o
  lugar dele (Nº 19) e o grid ficou Nº 01-32.
- Fotos novas chegam ~1280x1280 com o bicho pequeno no centro: recortar
  pelo contorno do bicho (margem ~4%) antes de reduzir para 800x800,
  para ficar no mesmo enquadramento das demais.
- Fotos dos bichos: fundo branco, quadrado, 800x800, .webp.
- Status em dez/2026: os 32 bichos têm foto publicada, nenhum card
  "Em breve" restante. Ao fotografar um bicho de fundo claro (ex:
  branco), usar fundo colorido na hora de fotografar para o recorte
  funcionar.

## Convenções de trabalho
- Manter HTML/CSS puro. Não introduzir build, npm, framework ou libs.
- Não usar localStorage/sessionStorage.
- Material de trabalho (banners, capas de produto etc.) fica em
  "Claude outputs/", que está no .gitignore: não vai ao repositório nem
  ao site público.
- Formatação mínima e responsiva (o site é acessado majoritariamente por
  celular, via QR code impresso na embalagem do produto).
- Antes de qualquer commit que vá ao ar, revisar comigo — cada push
  publica no site real que o QR da embalagem aponta.
