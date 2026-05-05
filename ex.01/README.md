# Loop-While

## 🧠 O que é o loop while?
O `while` é uma estrutura de repetição usada na programação para executar um bloco de código várias vezes enquanto uma condição for verdadeira.

Ele funciona como um teste: primeiro verifica a condição e, se ela for verdadeira, executa o código. Quando a condição se torna falsa, o loop é encerrado.

---

## ⚙️ Como funciona o while
O funcionamento do `while` segue um ciclo simples:

* Verifica a condição
* Se for verdadeira, executa o bloco de código
* Volta e verifica novamente
* Repete esse processo até a condição ser falsa

---

## 📌 Exemplo explicado
Imagine um contador que começa em 1 e vai até 5.

O loop vai repetir a ação enquanto o valor ainda for menor ou igual a 5, aumentando o valor a cada repetição. Assim, ele executa várias vezes de forma automática.

---

## ⚠️ Cuidado: loop infinito
Um dos erros mais comuns ao usar `while` é criar um loop infinito.

Isso acontece quando a condição nunca se torna falsa, geralmente porque a variável não é atualizada dentro do loop.
Nesse caso, o programa pode travar ou consumir muitos recursos do computador.

Por isso, é essencial garantir que a condição será alterada em algum momento.

---

## 🔍 Diferença entre while, for e do...while
* **while**: usado quando não sabemos exatamente quantas vezes o loop vai rodar. A condição é verificada antes da execução.
* **for**: ideal quando sabemos o número de repetições. É mais compacto e organizado para contagens.
* **do...while**: semelhante ao `while`, mas com uma diferença importante: o código executa pelo menos uma vez antes de verificar a condição.

---

## 🌍 Aplicações no dia a dia
O loop `while` é muito útil em diversas situações reais, como:

* Sistemas de login (enquanto a senha estiver incorreta)
* Jogos (enquanto o jogador ainda tiver vida)
* Processamento de dados (enquanto houver informações para ler)
* Menus interativos (enquanto o usuário não escolher sair)

---

## ✅ Boas práticas
Para usar o `while` corretamente, é importante:

* Garantir que a condição vai se tornar falsa
* Evitar loops infinitos
* Usar nomes de variáveis claros e organizados
* Manter o código simples e fácil de entender

---

## 💡 Dica importante
Use o `while` quando a repetição depende de uma condição que pode mudar de forma imprevisível.

Se você já sabe quantas vezes o código deve repetir, o `for` costuma ser a melhor escolha.

---

## 🚀 Conclusão
O loop `while` é uma ferramenta essencial na programação, pois permite automatizar tarefas repetitivas de forma inteligente.

Quando bem utilizado, ele torna o código mais eficiente, organizado e fácil de manter.