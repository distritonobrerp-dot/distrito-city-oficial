# Origem do espelho

Este diretório contém os arquivos de interface `html/` do recurso qb-inventory, obtidos do projeto QBCore no commit `dc3d07fc60139de569df38c5ac178ed4cada4577` e espelhados com uma adaptação local mínima dos caminhos de imagens. O formulário de upload do GitHub achatou o diretório `images/`, então os 289 PNGs ficam ao lado de `index.html` e as referências usam caminhos relativos `./`. A lógica do inventário não foi alterada. O projeto é distribuído sob GNU GPL-3.0; o texto integral da licença está no arquivo `LICENSE` ao lado.

A configuração Android `cdn.baseUrl` usa o caminho `qb-inventory-html/` deste repositório. A interface ainda carrega bibliotecas, fontes e ícones por CDNs externos, conforme as referências em `index.html` e `main.css`; o espelhamento dos arquivos do GitHub não migra esses serviços.
