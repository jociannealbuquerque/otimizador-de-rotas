# Otimizador de Rotas

Aplicativo de otimização de rotas de entrega: endereços por CEP + número, ponto de partida e melhor ordem de paradas no mapa.

## O problema

Quem faz entregas em vários endereços no mesmo dia costuma perder tempo e combustível decidindo a ordem das paradas de cabeça ou seguindo a ordem em que os pedidos chegaram. Isso gera idas e voltas desnecessárias, atrasos e desgaste do veículo. Além disso, digitar endereços completos no celular é lento e sujeito a erro.

## Como funciona

1. **CEP completa o endereço** — ao informar o CEP, o aplicativo preenche automaticamente rua, bairro, cidade e estado.
2. **Só o número da casa** — depois do CEP, basta digitar o número do imóvel (e um complemento, se houver), sem redigitar o endereço inteiro.
3. **Endereços em qualquer ordem** — as paradas podem ser cadastradas na ordem em que os pedidos chegam, sem preocupação com a sequência da entrega.
4. **Ponto de partida** — o usuário define de onde a rota começa (por exemplo, a loja ou o depósito).
5. **Cálculo da melhor rota** — o aplicativo calcula a ordem de paradas que reduz distância e tempo de deslocamento, exibindo o trajeto no mapa.
6. **Navegação parada por parada** — durante a entrega, o entregador segue para a próxima parada da lista otimizada, marcando cada entrega como concluída até finalizar a rota.

## Tecnologias

- Consulta de CEP para preenchimento automático de endereço
- Geocodificação e visualização de rotas em mapa
- Algoritmo de otimização da ordem de paradas (problema do caixeiro-viajante aplicado a entregas)
- Interface pensada para uso no celular pelo entregador

## Status

Projeto em desenvolvimento. Este repositório reúne a documentação inicial do produto; o código-fonte ainda não foi publicado.

## Créditos

Desenvolvido por JB Developer (Jocianne Albuquerque Santos), Teresina, PI.

---

> *"O coração do homem planeja o seu caminho, mas o Senhor lhe dirige os passos."*
> — Provérbios 16:9


