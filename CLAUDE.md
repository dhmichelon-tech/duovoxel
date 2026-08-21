# DuoZoo — site da coleção

Site estático (HTML/CSS puro, sem build/framework/dependências) da coleção
DuoZoo: 24 mini animais colecionáveis impressos em 3D pela DuoVoxel.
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
  logo DuoVoxel, wordmark DuoZoo, tagline, badge "Colecione!" que é um
  link âncora para a seção de kits (#kits).
- Grid da coleção: 24 cards. 18 têm foto real do animal; 6 são cards
  "mistério" (classe .misterio, placeholder "?") aguardando fotos.
- Seção de kits (#kits): 3 opções — 5, 8 e 12 unidades. Os botões
  "Colecione" ainda apontam para href="#" (trocar pelos links reais de
  compra na Nuvemshop/Mercado Livre/Shopee quando existirem).
- Rodapé: assinatura DuoVoxel.

## Identidade visual
- Fonte: Baloo 2 (Google Fonts)
- Paleta (CSS vars em :root): creme #FBE9D3, roxo #4E2A7E, grama #6FBF44,
  rosa #EC4E8B, teal #2BB5C4, laranja #F5821F, amarelo #FFC423,
  verde #8CC63F, azul #2E9BE0
- Imagens em .webp, otimizadas e leves (site inteiro < 300 KB)

## Grid: ordem e conteúdo dos bichos
- Ordem por cor persuasiva: cores quentes primeiro (laranja, vermelho,
  rosa, amarelo), depois frias (azul, verde), depois neutras (marrom,
  cinza). Ao adicionar bichos novos, manter essa lógica.
- Fotos dos bichos: fundo branco, quadrado, 800x800, .webp.
- Pendências conhecidas: 6 bichos ainda como "mistério" (fotos em
  produção), incluindo o panda (a foto anterior não recortava por ser
  branco sobre fundo claro — refotografar sobre fundo colorido).

## Convenções de trabalho
- Manter HTML/CSS puro. Não introduzir build, npm, framework ou libs.
- Não usar localStorage/sessionStorage.
- Formatação mínima e responsiva (o site é acessado majoritariamente por
  celular, via QR code impresso na embalagem do produto).
- Antes de qualquer commit que vá ao ar, revisar comigo — cada push
  publica no site real que o QR da embalagem aponta.
