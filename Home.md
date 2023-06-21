# Tutorial lampada em JavaScript

Para fazermos uma lampada em js que acenda iremos utilizar html e js apenas, primeiro criamos 2 botões utlizando:
   <button onclick="mudaGRE()">Led Verde</button>

    <button onclick="mudaRED()">Led Vermelho</button>
fazemos isso 2 vezes, dentro da tag button colocamos a função "onclick="mudaGRE()"" logo após isso pegamos a imagem da lampada, depois a inserimos utlizando a tag img

    <img id="myImage" src="led_gre.png">

chamamos a tag script no nosso codigo.

Dentro do script colocamos 3 funções, que serviram para mudar o estado da lampada

  <script>
function mudaRED(){
    document.getElementById('myImage').src='led_red.png'
}

function mudaGRE(){
    document.getElementById('myImage').src='led_gre.png'
}

function mudaIMG(img){
    document.getElementById('myImage').src=img;
}

 </script>  

e esta pronto voce tem uma lampada que acende e apaga, utilizr css para deixar sua pagina mais bonita