## Zasady pisania migawek

Tytuł migawki - zaczynamy z DUŻEJ litery, forma imperatywna, opis migawki w 1 krótkim zdaniu (NR SPRINTU, NR ZADANIA, co dodaje, co naprawia, usuwa itd) - max 50 znaków

pod tytułem spacja

potem ciało migawki (lista zaimplementowanych rzeczy) max 72 znaków w jednej linii

potem szczegóły implementacji, konkrety itp...

Polecam używać edytora tekstu do pisania migawek, możecie go ustawić następująco jak rzecze dokumentacja gita:

“Najprostszy sposób zatwierdzenia zmian to wpisanie git commit:
$ git commit

Zostanie uruchomiony wybrany przez ciebie edytor tekstu. (Wybiera się go za pośrednictwem zmiennej środowiskową $EDITOR — zazwyczaj jest to vim lub emacs, możesz jednak wybrać własną aplikację używając polecenia git config --global core.editor, które poznałeś w Rozdziale 1.).
Edytor zostanie otwarty z następującym tekstem (poniższy przykład pokazuje ekran Vima):

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
# On branch master
# Changes to be committed:
#   (use "git reset HEAD <file>..." to unstage)
#
#       new file:   README
#       modified:   benchmarks.rb 
~
~
~
".git/COMMIT_EDITMSG" 10L, 283C

Jak widzisz, domyślny opis zmian zawiera aktualny wynik polecenia git status w postaci komentarza oraz jedną pustą linię na samej górze. Możesz usunąć komentarze i wpisać własny opis, lub pozostawić je, co pomoże zapamiętać zakres zatwierdzonych zmian. (Aby uzyskać jeszcze precyzyjniejsze przypomnienie, możesz przekazać do git commit parametr -v. Jeśli to zrobisz, do komentarza trafią również poszczególne zmodyfikowane wiersze, pokazując, co dokładnie zrobiłeś.). Po opuszczeniu edytora, Git stworzy nową migawkę opatrzoną twoim opisem zmian (uprzednio usuwając z niego komentarze i podsumowanie zmian).”

Pełna dokumentacja gita:

https://git-scm.com/book/pl/v1/Podstawy-Gita-Rejestrowanie-zmian-w-repozytorium

Trzymajcie się tych zasad bo będzie zadyma w tyle osób przy jednym projekcie.

Przykład dobrej migawki:

git commit -m "Sprint#4, Task#7, add javadocs and tests for BoardUpdater class

- add javadoc for BoardUpdater class with links
- do general cleanup of a class
- remove unused variables, methods and imports
- add BoardUpdater test class
- add test_updateBoard happy path
- add some todos and mark issues"

Po wypchnięciu migawki link do niej ląduje w komentarzu pod wybranym zadaniem na tablicy, wraz z wszelkimi ważnymi informacjami jej dotyczącymi!

Migawka, która jest tytułem podczas Pull Request’a ma mieć nazwę “Closes: #numer_zadania”, żeby zadanie na Githubie od razu zostało zamknięte. https://help.github.com/en/articles/closing-issues-using-keywords

## Nazewnictwo gałęzi

Odbijamy się od deva!

Gałąź do nowego zadania nazywamy: “numer_zadania#nazwa_zadania”.
Przed “pull request’em” scalamy lokalnego aktualnego deva do swojej gałęzi i rozwiązujemy wszelkie konflikty, tak aby scalenie do zdalnej gałęzi “dev” był bezproblemowy. Po scaleniu do zdalnego “dev” usuwamy gałązkę.

## Struktura repozytorium



## Lista kroków przy recenzowaniu kodu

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
wszelkie code smells (https://blog.codinghorror.com/code-smells/)
Poprawność testów
Czy pokrycie jest odpowiednie
Czy testy są dobrze nazwane
Czy pisane w konwencji AAA
Czy wybrane testy posiadają Data Provider’y
Czy rzeczywiście sprawdzają to co powinny
Czy testują wszystkie przypadki nie tylko szczęśliwą ścieżkę


Robiąc recenzje należy szczegółowo opisać rzeczy do poprawy, oraz gdy recenzja odrzuca “pull request” podać wszelkie powody dlaczego, tak aby z napisanych komentarzy można było jednoznacznie określić lub wiedzieć co należy poprawić.

Recenzja kodu to nie 30 min tylko parę godzin, róbcie je dokładnie i szczegółowo. Fajny artykuł dotyczący dobrych praktyk podczas recenzowania kodu:

https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/

## Generowanie raportów

W lokalnym repozytorium odpalamy komendę:

mvn clean verify site

Po budowie projektu sprawdzamy raporty znajdujące się w folderze target/site. Polecam odpalić je w przeglądarce.
Jeśli projekt ma kilka modułów to dla każdego modułu będą niezależne raporty!

## System recenzowania

Po zrobieniu zadania bierzemy się za recenzowanie innego. Pamiętajcie, każde zadanie musi być zatwierdzone przez co najmniej 2 recenzentów. Śmiało można też prosić wybrane osoby o recenzje, jeśli mają na to czas. Zadanie, które przejdzie recenzje powinno znaleźć się w kolumnie “do scalenia” na tablicy zadań. Potem jest scalane do deva. Jeśli dev zostanie scalony z masterem to zadania lądują w kolumnie “wypchnięte i święte” i można je uznać za zamknięte.

Link do arkusza z listą rzeczy do sprawdzenia przy recenzji

https://docs.google.com/spreadsheets/d/1uuoCgoIVSwmyKQQ84DVPTRfGesfdLNsqI9mUijzng1Y/edit?usp=sharing
