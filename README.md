# 🌸 Camada, site e sistema para clínica de estética

Um projeto com duas partes separadas: o **site**, que atrai o cliente (é o que o público vê), e o **sistema**, onde o profissional trabalha.

| Parte | Para quem | Onde está | Abrir |
|---|---|---|---|
| 🌐 Site | Quem procura atendimento | `index.html` | https://thiago-porti.github.io/camada-estetica/ |
| 🗂️ Sistema | O profissional | `sistema/index.html` | https://thiago-porti.github.io/camada-estetica/sistema/ |

**Como as duas se ligam:** o pedido enviado pelo site aparece na tela Pedidos do sistema.

---

## 🌐 Site do cliente

![Site](preview.jpg)

- Desenho que mostra em que camada da pele cada procedimento age
- Planejador de datas antes de uma festa
- Rotina de cuidados por tipo de pele
- Formulário para pedir avaliação

---

## 🗂️ Sistema da clínica

![Sistema](sistema/preview.jpg)

- Agenda por sala e profissional, com aviso de conflito
- Ficha de avaliação e mapa do rosto para marcar pontos
- Sessões, pacotes e lote do produto usado
- Estoque com aviso de validade e quantidade mínima
- Relatórios, termo, financeiro e comissão da equipe

---

## 🛠️ Tecnologias Utilizadas

HTML, CSS e JavaScript puro, sem etapa de build.

---

## ⚙️ Como Executar

Na pasta do projeto, rode `python -m http.server 8000` e abra http://localhost:8000.

---

## 📝 Observações

É uma demonstração com pessoas fictícias. Os dados ficam só no navegador de quem usa, então os pedidos só chegam ao sistema aberto no mesmo navegador. Para uso real, é preciso acrescentar login e banco de dados.

---

## 📌 Autor

**Thiago Silva** · [GitHub](https://github.com/THIAGO-PORTI) · [LinkedIn](https://www.linkedin.com/in/thiago-silva49/) · [Portfólio](https://thiago-porti.github.io/)
