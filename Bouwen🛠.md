# Bouwen

Tijdens het bouwen ben ik structureel te werk gegaan. Ik ben begonnen met het maken van de buitenste box/ de achtergrond van de telefoon. In mijn breakdown schets had ik twee aparte sections voor de bovenste blokken. Bij het maken van de pagina kwam ik erachter dat het makkelijker was om het bovenste gedeelte (de zes blokken met informatie) in één section te zetten. Door flex-wrap: wrap te geven aan deze section kwam de blokken automatisch naast en onder elkaar te staan. Precies wat ik wilde! 

Verder heb ik <%= %> gebruikt om de data uit de database direct op mijn pagina te laten zien. Eerst had ik de naam op de volgende manier genoteerd: <%= member.name + member.prefix + member.surname %>. Dit zorgde ervoor dat mijn naam volledig aan elkaar stond zonder spaties. Ik kreeg de tip van Duneya om + "" te gebruiken tussen de member.name. Hierdoor staat nu mijn naam met spaties op het visitekaartje.  

Waar ik het meeste moeite mee had was de driehoek aan de onderkant van de popup, en het werkend maken van de pop up met behulp van Js.