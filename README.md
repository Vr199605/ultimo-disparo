# ÚLTIMO DISPARO

Jogo de sniper 3D para navegador, em um único arquivo HTML (Three.js). São 8 missões e 3 níveis de dificuldade, com balística.

## Como jogar

Abra `ultimo-disparo.html` em um navegador atual. É preciso internet, porque o Three.js vem de um CDN.

## Personagens

Os seis alvos principais usam fotos de referência presas ao esqueleto animado (os seguranças usam o visual de um deles). Os demais personagens são procedurais. De lado e de costas, as figuras de foto têm menos detalhe.

## Modelos .glb (opcional)

No topo do script, em `PERSON_MODELS`, troque `null` pelo caminho de um `.glb`. Se o arquivo falhar, o jogo usa o modelo procedural. Arquivos vizinhos exigem um servidor local ou https (não funcionam via `file://`).
