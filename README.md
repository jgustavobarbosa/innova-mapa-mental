# Mapa mental InnovaIA

Página interativa com o mapa mental da **InnovaIA**, hub de engenharia, dados e inteligência artificial e parceira estratégica da Ray.IA.

Publicada em **https://mapa.innovaia.tech** · site institucional: **https://innovaia.tech**

## O que a página mostra

- **Mapa mental navegável** (D3.js): clique nos ramos para abrir ou fechar, arraste para mover e use a roda do mouse ou o gesto de pinça para aproximar.
- **Produtos Innova.IA, powered by Ray.ia**: os 24 produtos do portfólio da Ray.IA, organizados em cinco eixos (judicialização e alto custo, compra e preço, hospital e alta complexidade, cuidado e acesso, dados e IA), com filtro por público, busca e painel de detalhe.
- **Parcerias estratégicas**: PRODABEL, e parcerias e pilotos pela TELEBRAS por meio da Ray.IA.
- **Parcerias**: Ray.IA, Biotech, MOSO (Hospital das Clínicas), FDTE e ECO.IA.
- **Captações**: editais públicos e crédito não reembolsável, com Ray.IA e Biotech como empresas parceiras.
- **Projetos**: HemoDigital e HemoFluxo, em parceria com a ECO.IA.

## Arquivos

| Arquivo | Função |
|---|---|
| `index.html` | A página inteira: HTML, CSS e JavaScript em um só arquivo |
| `logo-dark.png` | Logo horizontal da InnovaIA para fundo escuro |
| `.htaccess` | Define `index.html` como página inicial e bloqueia listagem de pastas e acesso a `.git` |
| `.cpanel.yml` | Instruções de deploy do cPanel (copia os arquivos para a pasta do subdomínio) |

É um site estático: não há build nem dependências para instalar. A única biblioteca externa é o D3 7.8.5, carregado do cdnjs.

## Como editar

Os conteúdos ficam em arrays no `<script>` no fim do `index.html`:

- `S`: produtos (nome, eixo, público, desafio, capacidades, uso da IA, indicadores)
- `PC`: cartões da seção de parcerias
- `T`: árvore do mapa mental

Para ver localmente, abra o `index.html` no navegador ou rode `python3 -m http.server` na pasta.

## Publicação no cPanel

1. Em **cPanel > Git™ Version Control > Create**, clone este repositório numa pasta fora da raiz pública (ex.: `/home/USUARIO/repositories/innova-mapa-mental`).
2. Confira em **cPanel > Domínios** a pasta raiz de `mapa.innovaia.tech` e, se não for `~/mapa.innovaia.tech`, ajuste `DEPLOYPATH` no `.cpanel.yml`.
3. Em **Manage > Pull or Deploy**, clique em **Update from Remote** e depois em **Deploy HEAD Commit**.

A cada mudança enviada ao GitHub, repita o passo 3.

## Identidade visual

Cores do manual da marca: azul `#009ACD`, preto `#05080D`, branco `#F4F7FA` e cinza `#A3ADB8`. Fonte DejaVu Sans.
