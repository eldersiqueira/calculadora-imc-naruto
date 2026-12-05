# Konoha Med — Calculadora de IMC

Aplicação web front-end minimalista de cálculo de Índice de Massa Corporal (IMC), desenvolvida em arquivo único (`index.html`) com **HTML5**, **CSS3** e **JavaScript Vanilla**, inspirada na Divisão Médica de Konohagakure (*Naruto*).

---

## Funcionalidades

- **Cálculo de IMC em Tempo Real:** Aceita valores decimais com vírgula ou ponto e realiza a conversão automática de altura caso seja informada em centímetros (ex.: `175`) ou metros (ex.: `1,75`).
- **Ficha Médica de Konoha:** Exibe o valor do IMC com precisão tabular, a classificação segundo a Organização Mundial da Saúde (OMS), uma **Patente Física** correspondente, o parecer da Divisão Médica e a faixa de peso saudável calculada para a estatura informada.
- **Indicador de Equilíbrio de Chakra:** Escala visual animada que posiciona o índice do usuário entre as faixas de classificação.
- **Alternância de Temas (Claro / Escuro):**
  - **Tema Claro (Konoha):** Paleta original em cinza neutro (`#F4F4F5`), branco (`#FFFFFF`), laranja (`#B84700`) e amarelo (`#FACC15`).
  - **Tema Escuro (Akatsuki):** Paleta noturna em preto profundo (`#09090B`), grafite (`#111113`) e vermelho carmesim (`#DC2626`), com persistência automática via `localStorage`.
- **Comparação com Shinobi de Referência:** Permite carregar perfis pré-configurados (*Naruto Uzumaki*, *Sasuke Uchiha*, *Rock Lee* e *Kakashi Hatake*) ou visualizar seus registros comparativos em aba dedicada.

---

## Tecnologias Utilizadas

- **HTML5** semântico e acessível (`aria-live`, `role="tablist"`, `role="tabpanel"`).
- **CSS3** com Custom Properties (CSS Variables) para alternância instantânea de temas, CSS Grid e Flexbox.
- **JavaScript Vanilla (ES6+)** sem dependências ou frameworks externos.
- **Google Fonts:** *Barlow Condensed* (títulos e patentes), *Work Sans* (interface e textos) e *Space Mono* (métricas numéricas com `tabular-nums`).

---

## Estrutura do Projeto

```text
├── index.html   # Aplicação completa (HTML, CSS e JavaScript integrados)
└── README.md    # Documentação do projeto
```

---

## Como Executar

1. Clone este repositório ou baixe os arquivos:
   ```bash
   git clone [https://github.com/seu-usuario/konoha-med-imc.git](https://github.com/seu-usuario/konoha-med-imc.git)
   ```
2. Acesse a pasta do projeto e abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge ou Safari). Não é necessário servidor local ou instalação de pacotes.

---

## Tabela de Referência (OMS)

| Faixa de IMC ($\text{kg/m}^2$) | Classificação OMS | Patente Física (Konoha Med) |
| :--- | :--- | :--- |
| Abaixo de 18,5 | Abaixo do peso | Genin — Reserva Baixa |
| 18,5 a 24,9 | Peso normal | Jounin — Equilíbrio Pleno |
| 25,0 a 29,9 | Sobrepeso | Chunin — Sobrecarga Leve |
| 30,0 a 34,9 | Obesidade Grau I | Alerta Médico · Grau I |
| 35,0 a 39,9 | Obesidade Grau II | Alerta Médico · Grau II |
| Igual ou acima de 40,0 | Obesidade Grau III | Protocolo Crítico · Grau III |

---

## Aviso

Esta ferramenta tem caráter estritamente **informativo, educacional e recreativo**, não substituindo a avaliação de profissionais de saúde.