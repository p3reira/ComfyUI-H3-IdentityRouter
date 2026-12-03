# ComfyUI H3 Identity Router

Várias personas (LoRAs) no mesmo vídeo do MiniMax H3, sem misturar os rostos.

🇺🇸 [Read in English](README.md)

> 🚧 Em desenvolvimento. O código será publicado após os testes finais.

## O problema

Carregar duas ou mais LoRAs de persona juntas no `LoraLoader` mistura os rostos:
cada personagem sai com um pouco da outra.

## A ideia

Um node para ComfyUI que aplica cada LoRA **só na região e no texto da própria
persona**, usando a atenção do próprio modelo para descobrir onde cada uma está
no vídeo.

## Resultados até agora

| Cena | Resultado |
|---|---|
| 2 personas com LoRAs fundidas (sem o node) | 9–31% dos rostos trocados |
| 2 personas com o Router | **0** de 312 rostos trocados (12 vídeos) |
| 3 personas com o Router | ninguém troca de lugar (97% na posição certa); uso recomendado |
| 4 personas com o Router | testado (24 vídeos): posição certa em 94–99% das amostras, mas a identidade dos rostos pequenos ainda é fraca; 3 continua sendo o uso recomendado |

Rostos pequenos (planos abertos com 3–4 pessoas) são o foco atual: eles têm poucos
pixels para a LoRA mostrar a identidade.

Testes numa GPU de 16 GB, em 864×480 e 1280×720. Resultados completos, instalação
e a receita de treino de LoRA recomendada vêm junto com o código.
