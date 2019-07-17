=== Konwencja pisania testów

Piszemy w konwencji Given When Then

==== Nazewnictwo testów

====== Testy jednostkowe:

W folderze `./src/test`

[source,java]
----
@Test
public class NazwaTest{...}
----

====== Testy integracyjne:

W folderze `./src/test-integration`

[source,java]
----
@Test
public class NazwaTestIT{...}
----

====== Nazwa dla pojedynczego testu:

`should_expectedBehavior_when_stateUnderTest(){...}`

Przykłady:

[source,java]
----
should_throwException_when_ageLessThan18(){...};
should_failToWithdrawMoney_forInvalidAccount(){...};
should_failToAdmit_ifMandatoryFieldsAreMissing(){...};
----

=== Lista kroków przy recenzowaniu kodu

Poprawne budowanie, jeśli projekt nie buduje się na Jenkinsie nawet nie sprawdzamy projektu

Czy projekt buduje się bez błędów i ostrzeżeń

Raporty Checkstyle, Sonara, Spotbugs, Jacoco itd. - czy błędy i ostrzeżenia wygenerowane w raporcie można na pewno zignorować

Czy jest dokumentacja do publicznych API

Czy dokumentacja jest napisana odpowiednio 

Czy szczegółowo tłumaczy funkcjonalność i działanie klas i metod.

Czy dokumentacja zawiera odpowiednie tagi i linki (@link, @author itp.)

Sprawdzamy czystość kodu - wg zasad z Clean Code wujka, czyli: 

modyfikatory dostępu

martwy kod

literówki, poprawny angielski

wszelkie https://blog.codinghorror.com/code-smells/[code smells]

Poprawność testów:

Czy pokrycie jest odpowiednie

Czy testy są dobrze nazwane

Czy pisane w konwencji GWT

Czy wybrane testy posiadają Data Provider’y

Czy rzeczywiście sprawdzają to co powinny

Czy testują wszystkie przypadki nie tylko szczęśliwą ścieżkę


Robiąc recenzję należy szczegółowo opisać rzeczy do poprawy oraz, gdy recenzja odrzuca “pull request” podać wszelkie powody dlaczego, tak aby z napisanych komentarzy można było jednoznacznie określić co jest do poprawy.

Recenzja kodu to nie 30 min tylko parę godzin, róbcie je dokładnie i szczegółowo. Fajny artykuł dotyczący dobrych praktyk podczas recenzowania kodu:

https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/[Best practices for peer code review]

=== Generowanie raportów

W lokalnym repozytorium odpalamy komendę:

`mvn clean verify site`

Po budowie projektu sprawdzamy raporty znajdujące się w folderze target/site. Polecam odpalić je w przeglądarce bo mamy proste i przejrzyste GUI. Jeśli projekt ma kilka modułów to dla każdego modułu będą niezależne raporty!

=== Link do arkusza z listą rzeczy do sprawdzenia przy recenzji

https://docs.google.com/spreadsheets/d/1uuoCgoIVSwmyKQQ84DVPTRfGesfdLNsqI9mUijzng1Y/edit?usp=sharing[Arkusz do recenzji]

=== System recenzowania

Po zrobieniu zadania wystawiamy "pull request" i bierzemy się za recenzowanie innego. Pamiętajcie, każde zadanie musi być zatwierdzone przez co najmniej 2 recenzentów. Śmiało można też prosić wybrane osoby o recenzje, jeśli mają na to czas. Zadanie, które przejdzie recenzje powinno znaleźć się w kolumnie “do scalenia” na tablicy zadań. Potem jest scalane do deva. Jeśli dev zostanie scalony z masterem to zadania lądują w kolumnie “wypchnięte i święte” i można je uznać za zamknięte.

=== Jenkins CI & CD & CD
image::https://www.edureka.co/blog/content/ver.1531477880/uploads/2018/07/Continuous-Integration-vs-Continuous-Delivery-vs-Continuous-Deployment-Continuous-Delivery-Edureka-1.png[CI & CD & CD]

Ciągłe dostarczanie będzie odbywać się stale o określonej godzinie lub po udanym scaleniu mastera z developem (oczywiście przetestowanym). Na serwerze produkcyjnym zawsze będzie trzymana też poprzednia wersja programu, która działała w razie jakichkolwiek problemów z najnowszą wersją.

Fajny arktyuł prosto tłumaczący CI na przykładzie Jenkinsa

https://dzone.com/articles/building-a-continuous-delivery-pipeline-using-jenk[CI & CD & CD]