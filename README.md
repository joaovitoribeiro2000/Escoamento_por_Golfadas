# Análise Interativa do Escoamento Bifásico

Laboratório digital para explorar o escoamento bifásico gás-líquido em tubo, com visualização 3D do regime *slug* (bolha de Taylor + golfada de líquido), gráficos de grupos adimensionais e uma aba de análise dimensional pelo Teorema Π.

**Acesse online:**  https://joaovitoribeiro2000.github.io/Escoamento_por_Golfadas/

> Se o seu repositório tiver outro nome, ajuste o endereço acima.

## O que dá para fazer

### Aba "Laboratório digital"

- **Ajustar os parâmetros do escoamento:**
  - dimensão de referência do tubo (mm) e comprimento (m);
  - densidade do líquido e do vapor (kg/m³);
  - viscosidade dinâmica do líquido e do gás/vapor (mPa·s);
  - velocidade superficial do gás e do líquido (m/s);
  - gravidade (m/s²) e tensão superficial (N/m);
  - geometria da seção: circular ou quadrada (de área equivalente).
- **Ver o escoamento em 3D**, com controles para a janela axial, a velocidade da animação, o diâmetro interno, a espessura, a altura, a quantidade e o tamanho das partículas. Também dá para pausar a animação, tornar o tubo transparente, reposicionar a câmera e reiniciar a vista.
- **Ler os grupos adimensionais** calculados na hora: Reynolds da mistura, Reynolds do gás, Froude e Eötvös, além da classificação do regime (laminar, transição ou turbulento).
- **Acompanhar os gráficos** de Reynolds × J, Froude × J e Eötvös × dimensão de referência (J é a velocidade superficial da mistura).
- **Observar a célula unitária 2D**, que mostra o efeito do número de Froude em um slug (líquido atrás e bolha de Taylor à frente).

### Aba "Análise dimensional • Variáveis repetidas • Teorema Π"

Executa no próprio navegador a matriz dimensional, o método das variáveis repetidas e a reconstrução dos grupos Π, com a geometria participando dos cálculos por meio da área e do diâmetro hidráulico equivalente.

## Como usar localmente

É um único arquivo HTML, sem dependências, sem CDN e sem instalação:

1. Baixe o arquivo `index.html`.
2. Abra com dois cliques em qualquer navegador moderno.

## Estrutura do repositório

```
escoamento_bifasico/
├── index.html   # a aplicação completa (HTML, CSS e JavaScript)
└── README.md    # este arquivo
```

## Limitações

Este projeto é **didático**:

- A visualização 3D é uma representação física e geométrica aproximada. Ela mostra uma bolha de Taylor avançando com filme líquido junto à parede, mas não reproduz dados experimentais.
- A célula unitária é um modelo conceitual, e algumas frações, como a de bolhas dispersas no slug, são calibradas visualmente.
- A célula unitária 2D usa correlações do artigo citado na própria página (Rodrigues et al., 2025). Consulte o texto da aplicação e a publicação original para os detalhes.
- A classificação do regime usa o número de Reynolds da mistura (laminar abaixo de 2300, transição até 4000 e turbulento acima), com fórmula de Blasius extrapolada na transição.

Não use os resultados para projeto de engenharia nem para decisões de segurança.
