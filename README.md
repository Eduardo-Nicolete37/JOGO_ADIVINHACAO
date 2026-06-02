<div align="center">

  <h1>🎲 Jogo de Adivinhação</h1>

  <p>
    <img src="https://img.shields.io/badge/Python-3.14-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
    <img src="https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge" alt="Status"/>
  </p>

  <p>Clássico jogo de adivinhar o número secreto no terminal, com dificuldades configuráveis e contador de tentativas.</p>

</div>

---

## Sobre o projeto

O computador sorteia um número aleatório dentro de um intervalo definido pela dificuldade escolhida. O jogador tenta adivinhar qual é, recebendo dicas a cada tentativa errada — se o número secreto é **maior** ou **menor**. Ao acertar, o jogo exibe quantas tentativas foram necessárias.

---

## Como funciona

1. O usuário escolhe a **dificuldade** no menu inicial.
2. Um número é sorteado com `random.randint()` dentro do intervalo correspondente.
3. A cada tentativa errada, o jogo informa se o número secreto é **maior** ou **menor**.
4. Ao acertar, exibe a **quantidade de tentativas** usadas.

---

## Modos de dificuldade

| # | Dificuldade   | Intervalo          |
|---|---------------|--------------------|
| 1 | Fácil         | 1 a 10             |
| 2 | Médio         | 1 a 100            |
| 3 | Difícil       | 1 a 1.000          |
| 4 | Personalizado | Você define o teto |
| 5 | Fechar o jogo | —                  |

---

## Exemplo de uso

```
╔═════════════════════════════════════════╗
║           Jogo da Advinhação            ║
╠═════════════════════════════════════════╣
║                                         ║
║ Por favor, escolha a dificuldade        ║
║ 1: Fácil - Entre 1 e 10                 ║
║ 2: Médio - Entre 1 e 100                ║
║ 3: Difícil - Entre 1 e 1000             ║
║ 4: Personalizado - Você escolhe o 'teto'║
║ 5: Fechar o jogo                        ║
╚═════════════════════════════════════════╝
```

**Partida em andamento:**
```
Faça uma tentativa: 50
Incorreto! O número é MAIOR, tente novamente
Nova tentativa: 75
Incorreto! O número é MENOR, tente novamente
Nova tentativa: 63
Parabéns! Você acertou em 3 tentativas
```

---

## Tecnologias utilizadas

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/random-Built--in-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/os-Built--in-blue?style=flat-square"/>
  <img src="https://img.shields.io/badge/sys-Built--in-blue?style=flat-square"/>
</p>

---

## Como executar

**Pré-requisitos:** Python 3.14 instalado.

```bash
# Clone o repositório
git clone https://github.com/Eduardo-Nicolete37/Jogo_Adivinhacao.git
cd Jogo_Adivinhacao

# Execute
python main.py
```

> Nenhuma dependência externa necessária — apenas bibliotecas built-in do Python.

---

## Autor

**Eduardo Nicolete**

[![GitHub](https://img.shields.io/badge/GitHub-Eduardo--Nicolete37-181717?style=flat-square&logo=github)](https://github.com/Eduardo-Nicolete37)

---

<div align="center">
  <sub>Feito com 🐍 e dedicação para aprender Python na prática.</sub>
</div>
