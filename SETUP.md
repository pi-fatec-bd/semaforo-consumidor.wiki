IDE: [IntelliJ](https://www.jetbrains.com/idea/download/)

Durante a instalação da IDE, mostrará a opção de baixar o jdk, caso apareça baixe a versão 14.0.2, caso não apareça, faça o download do [JDK 14.0.2 SE](https://www.oracle.com/java/technologies/javase-jdk14-downloads.html).

Depois da instalação da IDE e da JDK, clone o projeto cadastro-mais da branch master e abra o projeto no IntelliJ.

Após abrir o projeto clique em File -> Project Structure -> SDKs e configure igual a [imagem](https://i.imgur.com/M5S2Adv.png).

![Setup](https://i.imgur.com/M5S2Adv.png))

Com o JDK configurado e o projeto clonado tente rodar a classe Main, provavelmente demore para fazer o gradle build, que baixa todas as dependencias do build conforme configurado no arquivo build.gradle. Assim que subir a aplicação tente abrir no link http://localhost:4567/
Com sucesso no acesso do localhost sua máquina já está configurada corretamente.

### Cores básicas:
* azul:#58b3f5
* amarelo: #f49a1c