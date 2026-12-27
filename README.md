# Varal

Diz até que horas estender a roupa e quando recolher, conforme a previsão da sua cidade.

> Estenda até as 10h. Recolha antes das 15h.

HTML, CSS e JavaScript puros em um único arquivo. Sem dependências, sem build e sem chave de API.

## Funcionalidades

- Busca de cidades ou uso da localização do navegador
- Horários para camisetas, toalhas, jeans e lençóis
- Previsão para hoje, amanhã e depois de amanhã
- Varal ilustrado hora a hora, com a chance de chuva
- Frase pronta para mandar no WhatsApp
- Layout para computador e celular

## Rodar localmente

```bash
git clone https://github.com/SEU-USUARIO/varal.git
cd varal
python3 -m http.server 8000
```

Acesse <http://localhost:8000>. Também dá para abrir o `index.html` direto no navegador, mas a localização pode não funcionar assim.

## Publicar no GitHub Pages

1. No repositório, abra **Settings > Pages**.
2. Em **Source**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)` e salve.

## Estrutura

```
varal/
├── index.html   # estilos, cálculo e tela
└── README.md
```

No `<script>` do `index.html`:

| Parte | Função |
|---|---|
| `ROUPAS` e constantes | Ajustes de calibração |
| `lerDia` | Converte a resposta da API em horas do dia |
| `planejar` | Encontra o melhor período para secar |
| `frases` | Transforma o resultado em texto |
| `desenhar` | Atualiza a tela |
| `carregar` e `buscarCidades` | Consultam a API |

`lerDia`, `planejar` e `frases` não acessam a tela, então podem ser testadas isoladamente.

## Como funciona

1. A API informa a chuva e a evaporação (ET₀) de cada hora.
2. O código separa os períodos sem chuva entre o nascer e o pôr do sol, das 6h às 19h.
3. Em cada um, soma a evaporação até alcançar a água que a roupa precisa perder.
4. O último horário em que a roupa ainda seca vira o "estenda até".
5. A roupa deve ser recolhida uma hora antes da chuva ou, sem chuva, até o pôr do sol.

A Open-Meteo informa chuva e evaporação da hora **anterior**: o valor das 10h cobre das 9h às 10h. Por isso, `lerDia` usa o índice `h + 1`.

## Calibração

| Ajuste | Padrão | Significado |
|---|---|---|
| `agua` | camiseta 1.4, toalha 2.4, jeans 2.8, lençol 1.2 | Evaporação necessária para secar, em mm |
| `CHANCE_DE_CHUVA` | 50 | Chance, em %, que torna a hora chuvosa |
| `CHUVA_MM` | 0.3 | Chuva, em mm, que também conta se a chance for de 30% ou mais |
| `VALIDADE` | 30 min | Idade máxima da previsão ao voltar para a aba |

Os valores de `agua` são estimativas, não medições. Se a roupa sair úmida, aumente o número.

## Limitações

- O cálculo não considera sombra, cobertura ou varal dentro de casa.
- O resultado depende da previsão, que pode errar.

## Contribuir

Abra uma issue para relatar problemas ou sugerir mudanças. Medições reais de secagem ajudam muito: informe a cidade, a roupa, a hora em que estendeu e a hora em que secou.

## Dados e privacidade

- Previsão e busca de cidades: [Open-Meteo](https://open-meteo.com/), licença [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br). Mantenha o crédito no rodapé.
- A API gratuita é só para uso não comercial e tem [limites de chamadas](https://open-meteo.com/en/terms).
- A cidade e a roupa escolhidas ficam no `localStorage`. As coordenadas vão para a Open-Meteo; as do navegador são arredondadas para cerca de 1 km.
- A fonte Gabarito é carregada do Google Fonts.