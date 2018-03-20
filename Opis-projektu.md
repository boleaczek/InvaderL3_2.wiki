Gra typu Invader, zaprogramowana w języku C# przy użyciu biblioteki Windows2D lub w konsoli. Przykładowy gameplay: https://www.youtube.com/watch?v=D1jZaIPeD5w
Gameplay: Gracz używając przycisków strzałek porusza się od lewej do prawej, w dolnej części ekranu. Na górnej części ekranu poruszają się przeciwnicy. W losowych interwałach czasowych przeciwnicy strzelają w kierunku gracza(tj. w miejscu w którym znajdował się przeciwnik spawnuje się obiekt pocisku, przemieszczający się w dół), gracz może strzelać do przeciwników(to samo tylko na odwrót). Jeśli pocisk przeciwnika trafi gracza traci on jeden punkt życia z określonej puli(jeśli się skończy to gracz przegrywa), jeśli pocisk gracza trafia przeciwnika zostaje on zniszczony a gracz zdobywa określoną ilość punktów.
### Trzeba zaprogramować(wymagania funkcjonalne?):
* system poruszania się mobów
* system poruszania się gracza(prawo/lewo + strzał)
* kolizje(pocisk-mob, pocisk-gracz)
* punktacje
* punkty życia dla gracza
### Dodatkowo jeśli wystarczy czasu:
* osłony(takie jak na gameplayu) + jakiś system zniszczeń
* poruszanie się gracza w czterech kierunkach(prawo/lewo/góra/dół)
* jakieś power-upy dla gracza, np.większy rozrzut na pociskach
* multiplayer, przy użyciu socketów lub Signal R
