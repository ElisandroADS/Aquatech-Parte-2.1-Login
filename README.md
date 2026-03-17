# Aquatech-Parte-2.1-Login

# Login  

# HMTL 

 

<!DOCTYPE html> 

<html lang="pt-br"> 

 

<head> 

    <meta charset="UTF-8"> 

    <meta http-equiv="X-UA-Compatible" content="IE=edge"> 

    <meta name="viewport" content="width=device-width, initial-scale=1.0"> 

 

    <title>AquaTech | Login</title> 

 

    <link rel="stylesheet" href="login.css"> 

    <link rel="icon" href="assets/icon/favicon2.ico"> 

    <link rel="preconnect" href="https://fonts.gstatic.com"> 

</head> 

 

<body background-image= "https://img.freepik.com/free-photo/beautiful-light-reflection-jellyfish-aquarium_169016-20527.jpg";> 

 

    <!--Header--> 

 

    <div class="header"> 

        <div class="navbar"> 

            <h1>AquaTech</h1> 

            <div class="menu"> 

                <p>Inicial</p> 

                <p>Simulador</p> 

                <p>|</p> 

                <p><b>Login</b></p> 

                <p>Cadastro</p> 

            </div> 

        </div> 

             

    </div> 

 

 

    <div class="login"> 

   

        <div class="container"> 

            <div class="card"> 

                 

                <div class="formulario"> 

                    <h2 style="color: #FF69B4;">Olá de volta!</h2> 

                    <div class="campo"> 

                        <span style="margin-right: 52%;">E-mail:</span><br> 

                        <input id="email_input" type="text" placeholder="Login"> 

                            <br> 

                        <span style="margin-right: 52%;">Senha:</span> 

                        <input id="senha_input" type="password" placeholder="******"> 

                    </div>  

                     

                    <br><button class="botao" >Entrar</button> 

                </div> 

 

            </div> 

        </div> 

    </div> 

 

    <!--footer inicio--> 

    <div class="footer"> 

        <div class="container"> 

            <h4>Feito com amor por aluno &hearts; SPTech &copy; 2024</h4> 

            <span class="version">v1.0.0</span> 

        </div> 

    </div> 

    <!--footer fim--> 

 

</body> 

 

</html> 

 

 

 

# CSS 

 

body 

{ 

    background-image: url(..//assets/imgs/bg-jelly-fish-para-home.png); 

    margin: 0; 

     

    background-size: cover; 

     

 

} 

 

.header 

{ 

    background-color: black; 

     

} 

.navbar h1 

{ 

    color:cyan; 

} 

 

.navbar 

{ 

    background-color: black; 

    width: 50px; 

    height: 60px; ; 

    text-align: center; 

    padding: 20px; 

    position: relative; 

 

    align-items: center; 

    display: flex; 

    justify-content: space-between; 

     

} 

 

.card 

{ 

    padding-bottom: 20%; 

    margin-left: 32%; 

    display: flex; 

     

} 

card h2 

{ 

    color: pink; 

    padding-left: 10%; 

} 

 

 .formulario 

{ 

    background-color: #D3d3d3; 

    width: 500px; 

    height: 220px; 

    border-radius: 6%; 

    text-align: center; 

    margin-top: 20%; 

 

     

} 

 

 

 

.footer 

{ 

    background-color: aqua; 

    margin-top: 1%; 

     

     

} 

 

formulario botao 

{ 

    margin-top: 40%; 

    border-radius: 6%; 

     

     

} 

 

#email_input 

{ 

    border-color: aqua; 

    width: 300px; 

    height: 30px; 

     

} 

#senha_input 

{ 

    border-color: aqua; 

    width: 300px; 

    height: 30px; 

    

} 

 

.campo 

{ 

     

    text-align: center; 

     

     

} 

 

.botao 

{ 

    background-color: #C11C84; 

    border-radius: 6%; color: white; 

    margin-bottom: 20%; 

    width: 80px; 

    height: 12%; 

    border-radius: 10%; 

} 

 

.menu 

{ 

    display: flex; 

    padding-left: 2100%; 

    gap: 0px; 

    align-items: center; 

     

     

} 

 

.menu p 

{ 

    color: yellow; 

    padding: 5px; 

    

   

 

    

} 

 

 

 
