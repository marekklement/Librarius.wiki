# Cíl projektu:
 
Vytvoření největšího antikvariátu v České Republice.
 
## Přínosy pro uživatele
* Sjednocení nabídky použitých knih
* Zjednodušení přístupu k levným knihám
* Možnost jednoduchého prodeje knih z domova
* Jednodušší orientace na stránkách – stránky antikvariátů jsou často nepřehledné
 
## Přínosy pro antikvariáty
* Nový marketingový kanál
* Zvýšení prodejů za nulové výdaje
* Nulové výdaje na web support
 
# Business požadavky
 
## Obecné požadavky
* Vytvoření softwaru pro jednodušší a sjednocené propojení nabídky použitých knih s poptávkou
* Zavedení tohoto softwaru do provozu
## Požadavky softwaru
* Práce s databází dostupných knih
* Uživatelské rozhraní
* Sběr dat – možnost propojení dat s Google Analytics nebo podobným analytickým programem
* Možnost propojení uživatelů v podobě chatu nebo jiné komunikační brány

# Finanční plán

## Odhad nákladů
* Zminimalizování nákladů – nezisková společnost
* Bude potřeba pro začátek vytvořit a zprovoznit 3 části:
* Backend – 3 programátoři – odhad pracnosti: 500 hodin (dohromady)
* Frontend – 2 programátoři – odhad pracnosti: 400 hodin (dohromady)
* Connectory – Pro začátek databázový connector a CSV connector
* Každý Connector 180 hodin a jeden programátor na každý
* Dohromady bude potřeba na projektu minimálně 1260 hodin. 
* Při platu průměrně 350,-/h máme výdaje 1260*350 = 441 000,-
* Průměrně při počtu 5 programátorů stráví na tomto projektu jeden 31,5 mandays
* Dalším výdajem je pronájem webového prostoru - cca 2000,-
* **TCO: 443 000,-**

## Financování
Financování projektu bude realizováno pomocí grantů a sponzorů. Jedná se o neziskovou organizaci, které sama o sobě může mít pouze minimální příjmy.

* Již se nám podařilo zajistit grant od Google na cca 10000$ na reklamu měsíčně
* Pomáháme dobré věci

## Příjmy
Příjmy budou vzhledem k statusu neziskové organizace nulové. Nicméně stále pomáháme dobré věci.

# Návrh implementace

## Database:
1)	School database slonk.fel… – free for testing purpose maybe 
2)	For future we have webhosting on Endora
## Development of Backend:
### 1)	Python
-	Flask(connecting data from python to html)
-	jinja2(for using data from app in HTML)

**Pros:** 	
- easy to implement
- some experience with web application

**Cons:** 	
- maintainability
- not all members are used to code in Python
### 2)	Java - Java Servlet and JSPs(implement HTML technology) using Apache Tomcat for servlet for dynamic response and data persistence
- JDBC 			- for database (ideally with hibernate)
- Java Maven, Gradle 	- for better implementation
- Rest api 		- creating web services
- Java Spring 		- building web applications 
- JPA 			- describes management of relational data in applications using Java

**Cons:** 	
* almost no experience with this technology (web technology)
* Harder than python implementing

**Pros:** 	
* learn new things
* All are experienced in Java console app
* preferable for our subject
	
	
## Development of Frontend
- jQuery, JavaScript – for other custom functionality on the Website
- CSS – for better design  of the app
- html – necessary for running the app
For developing our Frontend web application we practically use only these options, there are probably no other tools that would be more helpful than those.

## Testing of application
- Unit tests
- Groovy 
- Spock framework
Those testing tools will be used at the beginning after we release some alpha version, we will probably test it manually.


# Další analýzy
* [SWOT analýza](https://github.com/marekklement/Librarius/wiki/SWOT-anal%C3%BDza)
* [FURPS analýza](https://github.com/marekklement/Librarius/wiki/FURPS-anal%C3%BDza)

# UML diagram
* [UML Librarius](https://github.com/marekklement/Librarius/blob/develop/Documentation/UML/Librarius_UML.xml)