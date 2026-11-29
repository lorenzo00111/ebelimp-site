# Site Ebelimp

Site de uma página da Ebelimp, que vende produtos de limpeza em galão de 5 L para escolas, condomínios e empresas.

Para ver o site, abra `index.html` no navegador. Não precisa instalar nada.

## Onde editar

Tudo fica no bloco **EDITE AQUI** dentro do `<script>` do `index.html`.

- `WHATSAPP`: número só com dígitos, por exemplo `"5541999998888"`. Enquanto estiver vazio, os botões mostram "em breve".
- `PRODUTOS`: lista do catálogo, com os campos `nome`, `cat` (categoria), `emb` (embalagem), `info`, `preco` e `foto` (opcional).
  - Preço: custo × 1,40, arredondado para o ,90 mais próximo. Use `null` para mostrar "Sob consulta".
  - Foto: coloque o arquivo em `fotos/` e escreva `foto:"fotos/nome.jpg"`. Sem foto, aparece o desenho do galão com a logo.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro (HTML, CSS e JS) |
| `logo-ebelimp.svg` | Logo |
| `ceu.jpg` | Fundo de céu do topo |
| `intro-casa.mp4`, `intro-casa.webm`, `intro-casa-poster.jpg` | Vídeo da abertura |

## Pendências

- Número de WhatsApp
- Endereço
- Formas de pagamento e nota fiscal
- Fotos reais dos produtos com rótulo Ebelimp
