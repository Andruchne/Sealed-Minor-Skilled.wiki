<div align="center">
<h1> Sprites & Animations </h1>
For this project, all assets were self-created.<br>
Through this, I was able to learn a great deal about pixel art, color usage, as well as animations for both objects and characters.<br>
Especially thanks to iterative improvements to the assets, I was able to see the progress I made in this process.
<br><br>

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/4eacf1ff-5d7a-4cf6-af05-bc704bde5d87">
    <img alt="icon1" width="504" height="720" src="https://github.com/user-attachments/assets/b7e47865-215f-466e-b7c6-8c0163688337">
  </picture>
<br><br><br>
<h1> Shaders </h1>
Shaders were used for water effects, as well as for managing tilesets properly.<br>
Advantages of doing it this way, specifically for the tileset, were the configurability.<br>

<h2> Tileset </h2>
Seperating the tileset shapes into two channels, made it possible to handle those areas within shader scripts.<br>
As such, the blue channel was used for water, while the red channel was used for the ground.<br>
<br>
<img width="256" height="256" alt="Cave_Ground" src="https://github.com/user-attachments/assets/675fa7d3-cece-4bcb-9f2a-1c82ebcc39e3" />
<img width="256" height="256" alt="Stone_Ground" src="https://github.com/user-attachments/assets/61855754-443a-4232-9ab9-e565be28065c" />
<img width="256" height="256" alt="Stone_Ground_Moss" src="https://github.com/user-attachments/assets/edb608c2-f542-4b94-b149-194b9d57e38c" />
<img width="256" height="256" alt="Water" src="https://github.com/user-attachments/assets/734057c9-e65e-41e2-97f7-c32419750365" />
<br>
<img width="493" height="561" alt="tiles" src="https://github.com/user-attachments/assets/f2b80ab5-0c8c-4093-aad3-a8649b6b3417" />
<br>

<h2> Water Shader </h2>
To make the water look slightly more similar to water, a shader was created to make it move.<br>
<br>
<img src="https://github.com/user-attachments/assets/ff5b414b-d4be-4105-9b92-51f281fd8cb6" alt="water">
<br>

<h2> Line Shader </h2>
By making the line inside the soul minigame change its light using shaders, I was able to make it look more interesting.
<br><br>
<img src="https://github.com/user-attachments/assets/41269b9f-676a-4344-a9dd-336eed4d857e" alt="line">


<br><br><br>

<h1> Save & Load System </h1>
This system was implemented, to easily be able to try other possibilities inside the demo.<br>
By saving all data tagged as "GameObject" onto a file, and reinstantiating the world with that data,<br>
this system was put in place.<br>
<br>
All UI functionalities were custom made as well.
<br><br>

<img src="https://github.com/user-attachments/assets/f69ad5d0-35f3-404e-a3ac-8fc7314fdbf7" alt="saveload">

<br><br><br>

<h1> Dialogue System </h1>
A custom dialogue system was developed, to be able to have pop-up dialogue in the game.<br>
Benefits to this, opposed to using established plugins, was that I was able to control it however I liked,<br>
without having to deep dive into foreign setups or logic.<br>
<br>
Additionally, the localization system of Godot was used, to get familiar with localization in games.<br>
As such, an excel sheet was used which held all the dialogue IDs and translations, referenced inside the dialogue logic.
<br><br>

<img src="https://github.com/user-attachments/assets/96f45233-469e-4298-ab75-247ac606b8a5" alt="dialogue">
<img src="https://github.com/user-attachments/assets/34a63666-f5c4-4b76-bb9a-e8c9b8e81c46" alt="excel" width="35%">
<img src="https://github.com/user-attachments/assets/0e279eb3-a09e-44c6-a98b-3f12c0f87e65" alt="inspector" width="35%">

<br><br><br>

<h1> Choices Matter </h1>
One thing that always interests me in games, is the possibility to make the same scenario be different,<br>
based on the decisions the player makes.<br>
<br>
In this game, using a memory system, your decisions also matter, affecting the way you get treated,<br>
and possibly how you experience this small demo overall.<br>
<br>
Even though the core gameplay stays the same, it's still a good base of experience,<br>
for more complex interactions and consequences for future projects.
<br><br>

<img src="https://github.com/user-attachments/assets/95cf896b-9be5-4fd5-9648-ff8982b8f28e" alt="cobwebPick">
<br>
<img src="https://github.com/user-attachments/assets/5e8a84a3-1458-4803-9f4d-b6aead692b2e" alt="1" width="25%">
<img src="https://github.com/user-attachments/assets/c4985c29-fc69-4bf6-83ab-b6ce20e624b1" alt="2" width="25%">
<img src="https://github.com/user-attachments/assets/1e7b714c-6074-4fd5-bfe7-74ea56412d9e" alt="3" width="25%">

<br><br><br>
