# Tarefa 4 - Parte 2: Captura de movimento com DeepMotion

**Dupla:** Luiz Gustavo Ferreira Filho: 163943
           Jorge Luís de Freitas Junior: 1641037

## O que foi feito
Usamos o DeepMotion Animate 3D para gerar animações 3D a partir
de vídeos comuns, sem marcadores nem sensores.

- Luiz Gustavo: dança "Justiça Laranja" ([vídeo de origem](https://www.youtube.com/watch?v=lLjlF3GNFlc&pp=ygUYb3JhbmdlIGp1c3RpY2Uga2lkIGRhbmNl))
- Jorge Luís: "Passinho do Romano" ([vídeo de origem](https://www.youtube.com/watch?v=f_6sFWCbhDw&pp=ygUScGFzc2luaG8gZG8gcm9tYW5v))

## Passos
1. Upload no DeepMotion e escolha do personagem
2. Processamento da captura de movimento
3. Exportação em FBX e MP4

## Arquivos
- `src/`: animações em FBX
- `presentation/`: vídeos de demonstração em MP4

## Limitações observadas
- Cabeça fora do enquadramento no vídeo original, o que prejudica o rastreio dessa parte
- Cena escura e objetos na frente das pernas dificultam a detecção
- Plano gratuito limita a duração dos vídeos e a quantidade de créditos
