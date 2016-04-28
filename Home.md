### Webová aplikácia na generovanie životopisov 
Tento projekt má za ciel vytvoriť webovú aplikáciu v programovacom jazyku Java, ktorá umožní vygenerovať životopis.

[README](https://github.com/lenkahe/PB138-CvGeneration/blob/master/README.md)

## Oficiálne zadanie

Aplikácia umožní následujúce:

* Vytvoriť si profil. Aplikácia bude umožňovať registráciu a následne autentizáciu užívateľa.
* V tomto profilu vyplniť základné údaje obecne používané v životopisoch (prac. skúsenosti, vzdelanie, kontaktné informácie) a tie budú uložené v XML súboroch (alternatívne v XML databáze).
* Vygenerovať si životopis vo formáte PDF
* Aplikácia bude obsahovať jednoduchý preklad tých častí CV, ktoré sú obecné (napríklad hlavička "Vzdelanie", "Education").

K vygenerovaniu životopisu využite Latex. Konkrétne použite nejaký štýl, ktorý sa vám páči (môžete nájsť pomocou http://ctan.org/). Najprv konvertujte XML pomocí XSLT transformácie a následne spustite Latex k vygenerovaniu PDF.

Ako servletový kontajner použite Jetty alebo Tomcat.

Projekt musí byť jednotkovo testovaný.

## Vývojári:

* [Lenka Heldová](https://github.com/lenkahe) (vedúca tímu): Latex, security

* [Juraj Galbavý](https://github.com/galbavyj): front end, XSLT transformácia

* [Pavel Ježek](https://github.com/pajajezek): JUnit, XML 

* [Marek Perichta](https://github.com/Medzikarp): front end, REST

### Vedúci projektu:
* [RNDr. Filip Nguyen](https://github.com/nguyenfilip)

### Vedenie predmetu PB138:
* doc. RNDr. Tomáš Pitner, Ph.D. [+](https://github.com/tpitner)
* Mgr. Luděk Bártek, Ph.D. [+](https://github.com/ludekbartek)
* RNDr. Adam Rambousek [+](https://github.com/rambousek)
