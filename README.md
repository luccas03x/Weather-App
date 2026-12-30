<h1 align="center">🌦️ Weather App</h1>

<p align="center">
  Um app de clima em que você digita o nome de uma cidade e vê como está o tempo lá agora: temperatura, umidade e vento.
</p>

<p align="center">
  <a href="https://luccas03x.github.io/Weather-App/"><strong>Acessar o site »</strong></a>
</p>

<p align="center">
  <img alt="Prévia do site: o clima de São Paulo no computador, o de Londres no celular e o aviso de localização não encontrada" src="./readme/banner.jpg" width="100%">
</p>

## 📌 Sobre

Esse é um site feito só com HTML, CSS e JavaScript. Fiz ele em 2024, acompanhando o vídeo [**Weather App using HTML CSS & Javascript**](https://www.youtube.com/watch?v=2jjR-iGxVYM), do canal **Codehal**.

Os dados vêm da API do [OpenWeather](https://openweathermap.org/), que devolve o clima atual de cidades do mundo todo.

Para usar, é só digitar o nome da cidade e clicar na lupa ou apertar `Enter`. 🔍

## ✨ Funcionalidades

- Busca do clima atual pelo nome da cidade
- Temperatura em °C, descrição do tempo, umidade e velocidade do vento em km/h
- Imagem que muda de acordo com o tempo: sol, nuvens, chuva, neve ou névoa
- Aviso de "Localização não encontrada!" quando a cidade não existe
- Card que começa só com a busca e cresce para mostrar o resultado
- Animação de troca entre o resultado antigo e o novo a cada busca

## 🛠️ Tecnologias

- HTML
- CSS
- JavaScript
- API do OpenWeather (dados do clima)
- Boxicons (ícones)
- Google Fonts (fonte Poppins)
- Git e GitHub
- GitHub Pages (hospedagem)

## 🔧 O que eu mudei nesta revisão

Em 2026, revisei o projeto com a ajuda do **Claude**, que encontrou e corrigiu estes problemas:

- O vento aparecia com o valor errado. A API manda em metros por segundo, e agora o site converte para km/h.
- A busca só funcionava clicando na lupa. Agora também dá para apertar `Enter`.
- Parte dos textos estava em inglês. Agora tudo aparece em português, até a descrição do tempo, que já vem traduzida da API.

## 🧠 O que eu aprendi

- Buscar dados de uma **API** com `fetch` e ler a resposta em JSON usando `.then`
- Montar o endereço da API com template strings, passando a cidade e a unidade de medida
- Tratar o erro 404 para avisar quando a cidade não é encontrada
- Escolher a imagem certa para cada tempo com `switch`
- Atualizar os textos da página com os dados que chegam da API
- Copiar um elemento com `cloneNode` e colocar ele na página com `insertAdjacentElement`, para animar a troca dos resultados
- Controlar o tempo das animações com `setTimeout`, `transition` e `transition-delay`
- Fazer o efeito de vidro no card com `backdrop-filter: blur`

## 🙏 Créditos

Esse é um projeto de estudo feito acompanhando o [vídeo](https://www.youtube.com/watch?v=2jjR-iGxVYM) do **Codehal** no YouTube, de onde veio o layout.

Os dados do clima são do [OpenWeather](https://openweathermap.org/), os ícones são do [Boxicons](https://boxicons.com/) e a fonte Poppins é do [Google Fonts](https://fonts.google.com/specimen/Poppins).
