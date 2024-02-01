# C#

C# on C-kielten perheeseen kuuluva käännettäbä ohjelmointikieli. Se on rakennettu aluperin Microsoftin ekosysteemiä ajattellen. Alkuperäisenä ajatuksena on ollut luoda perus C-kieltä joustavampi, mutta C++ kieltä yksinkertaisemoi ohjelmointikieli kaupallishallinnollisten sovellusten rakentamiseen. Nykyisin kielellä voi tehdä myös pelejä. 

Kielellä voi luoda konsolisovelluksia (console application) ja graafisisen käyttöliittymän omaavia ohjelmia. Windows-ekosysteemissä käytetään kahta eri työvälinettä Windows Forms perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foundation (WPF) 

C# on oliokieli (Object Oriented Programming, OOP) Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). Esim voimme määritellä luokan ihmiselle ja määritellä, että hänellä on ominaisuuksia, kuten:

* ikä
* pituus
* paino 
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan kentiksi (field) ja vasta luokasta johdetussa (instantiated) oliossa niitä kutsutaan ominaisuuksiksi. Luokkaan voidaan myös määritellä funktioita, joita olio-ohjelmoinnissa kutsutaan metodeiksi. Metodien avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms.

Kun luokkaan tai ylipäänsä C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). Käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä ennen kuin muuttujalle annetaan arvo. Useimmissa tulkkikielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

| Englanti | Suomi | Käyttötarkoitus
|---|---|---|
int | kokonaisluku 32 bittiä, mukana etumerkki | Numerot ilman desimaaliosaa, esim. 5
long | kokonaisluku 64 bittiä, mukana etumerkki | 846357865834
char | kirjain | Yksittäinen merkki, esim. "k" huomaa kirjoitusasun lainausmerkit
string | merkkijono | Useammasta kirjaimesta koostuva teksti, esim. "Kalle" voidaan myös käyttää puolilainausmerkkejä tarvittaessa, esim. 'Kalle "Seppo" Korhonen' suositeltavaa on kuitenki käyttää täysiä lainausmerkkejä "Kalle's favourite programming language is Python"
bool | totuusarvo | Boolen algebran totuusarvo true (tosi) ja false (epätosi)
decimal | desimaaliluku | suuri numeerinen tarkkuus max 29 numeroa
float | perustarkkuuden liukuluku | tarkkuus max 9 numeroa
double | kaksoistarkkuuden liukuluku | tarkkuus max 17 numeroa

> :bulb: Kokonaislukuja on useita. Jos haluaa pelkästään positiivisia lukuja voi lisätä tietotyypin eteen u-kirjaimen (unsigned, etumerkitön). Tämän eteen voi vielä lisätä n-kirjaimen (native), jolloin saadaan käyttöjärjestelmän maksimi.


https://github.com/TiViOpetus/CsharpHarjoitukset/wiki/C%E2%80%90sharp#c




