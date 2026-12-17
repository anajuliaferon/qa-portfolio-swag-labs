# 🧪 Portfólio de QA Manual — Swag Labs

Projeto prático de testes manuais, documentação em **BDD/Gherkin** e reporte de defeitos realizado no ambiente de testes [Swag Labs (SauceDemo)](https://www.saucedemo.com).

## 📋 Escopo Testado
- Autenticação (Login)
- Validações de campos obrigatórios e segurança
- Fluxo completo de compras (Checkout)
- Identificação de defeitos com o usuário `problem_user`

---

## ⚠️ Nota de Ambiente (Falso Positivo)
- **Ocorrência:** Ao acessar o site com a tradução automática do Chrome ativada para português, os nomes de usuário e senha de exemplo exibidos na tela foram traduzidos literalmente, levando ao erro `Epic sadface: Username and password do not match any user in this service`.
- **Classificação:** Falso positivo (comportamento causado pelo ambiente/navegador, e não um defeito do sistema).
- **Resolução:** Desativada a tradução automática da página para uso das credenciais originais em inglês.

---

## ✅ Casos de Teste Executados (`standard_user`)

### CT-01: Login com sucesso (Caminho Feliz)
- **Dado** que estou na tela de login do Swag Labs
- **Quando** preencho o usuário válido `standard_user` e a senha válida `secret_sauce`
- **E** clico no botão `Login`
- **Então** o sistema deve autenticar o usuário e redirecionar para a página de produtos (`inventory.html`).
- **Status:** Passou ✅

### CT-02: Login com senha inválida
- **Dado** que estou na tela de login do Swag Labs
- **Quando** preencho o usuário `standard_user` e uma senha incorreta
- **E** clico no botão `Login`
- **Então** o sistema deve barrar o acesso e exibir `Epic sadface: Username and password do not match any user in this service`.
- **Status:** Passou ✅

### CT-03: Login com campos vazios
- **Dado** que estou na tela de login do Swag Labs
- **Quando** deixo os campos `Username` e `Password` em branco
- **E** clico no botão `Login`
- **Então** o sistema deve impedir o acesso e exibir `Epic sadface: Username is required`.
- **Status:** Passou ✅

### CT-04: Checkout com campos obrigatórios em branco
- **Dado** que estou na tela de Checkout com 1 item no carrinho
- **Quando** deixo `First Name`, `Last Name` e `Zip/Postal Code` em branco e clico em `Continue`
- **Então** o sistema deve impedir o avanço e exibir `Error: First Name is required`.
- **Status:** Passou ✅

### CT-05: Segurança — Bloqueio de cópia no campo de senha
- **Dado** que estou na tela de login do Swag Labs
- **Quando** digito uma senha no campo `Password` (`type="password"`) e tento copiar (`Ctrl + C`)
- **Então** o navegador deve impedir a cópia do texto mascarado para a área de transferência.
- **Status:** Passou ✅

### CT-06: Checkout completo e geração de recibo em PDF
- **Dado** que estou na tela de Checkout com `Sauce Labs Bike Light` (`$9.99`)
- **Quando** preencho os dados obrigatórios, clico em `Continue` e finalizo em `Finish`
- **Então** o sistema deve exibir `Thank you for your order!` e gerar o recibo em PDF com o cálculo correto (`Item total: $9.99` + `Tax: $0.80` = `Total: $10.79`).
- **Evidência:** `swag-labs-order-2026-12-17_17-02-21.pdf`
- **Status:** Passou ✅

---

## 🐞 Defeitos Encontrados (`problem_user`)

### [BUG-001] Imagens de todos os produtos substituídas por imagem incorreta
- **Severidade:** Média | **Prioridade:** Alta
- **Ambiente:** Google Chrome / Windows — `/inventory.html`
- **Passos para Reproduzir:** Fazer login com `problem_user` / `secret_sauce` e observar a vitrine.
- **Resultado Esperado:** Cada produto deve exibir sua respectiva foto.
- **Resultado Atual:** Todos os 6 produtos exibem a mesma foto incorreta (cachorro com bola de tênis).

### [BUG-002] Campo "Last Name" no Checkout sobrescreve o "First Name"
- **Severidade:** Crítica / Bloqueante | **Prioridade:** Crítica
- **Ambiente:** Google Chrome / Windows — `/checkout-step-one.html`
- **Passos para Reproduzir:** Logar com `problem_user`, adicionar produto ao carrinho, ir ao `Checkout`, preencher `First Name`, tentar digitar no `Last Name` e clicar em `Continue`.
- **Resultado Esperado:** O texto digitado deve permanecer no campo `Last Name`, permitindo finalizar a compra.
- **Resultado Atual:** O texto digitado no `Last Name` sobrescreve o `First Name` (exibindo apenas a última letra) e o `Last Name` fica vazio, gerando `Error: Last Name is required`.
- 
### [BUG-003] Botão "Add to cart" não funciona em 3 produtos do catálogo (`problem_user`)
- **Severidade:** Alta | **Prioridade:** Alta (impede a compra de metade do catálogo)
- **Ambiente:** Google Chrome / Windows — `/inventory.html`
- **Usuário afetado:** `problem_user`
- **Passos para Reproduzir:**
  1. Realizar login no Swag Labs (`saucedemo.com`) com `problem_user` e `secret_sauce`.
  2. Na vitrine de produtos (`inventory.html`), clicar no botão `Add to cart` dos produtos:
     - `Sauce Labs Bolt T-Shirt` ($15.99)
     - `Sauce Labs Fleece Jacket` ($49.99)
     - `Test.allTheThings() T-Shirt (Red)` ($15.99)
  3. Observar o estado dos botões e o contador do ícone do carrinho.
- **Resultado Esperado:** O botão deve mudar para `Remove` e o contador do carrinho deve incrementar a cada produto adicionado.
- **Resultado Atual:** Os botões `Add to cart` desses 3 produtos não respondem ao clique, permanecem como `Add to cart` e os itens não são adicionados ao carrinho (que permanece travado nos outros 3 itens).
- **Evidência:** Print da tela `inventory.html` exibindo os 3 produtos afetados com o botão `Add to cart` inalterado.
