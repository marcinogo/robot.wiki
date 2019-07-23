## Sonar z bazą danych - [Install the Server](https://docs.sonarqube.org/latest/setup/install-server/):
1. Pobrać paczkę ze strony [źródła SonarQube](https://www.sonarqube.org/downloads/), ale nie najnowszą wersję. Trzeba rozwinąć zakładkę "show all versions" i wybrać wersję SonarQube 7.7.
2. Rozpakować ją w dowolnym miejscu (może być /opt/sonarqube).
3. W pliku /sonarqube/conf/sonar.properties trzeba ustawić **sonar.jdbc.username**, **sonar.jdbc.password** oraz **sonar.jdbc.url**, odpowiednio dla naszej bazy.
4. W folderze /sonarqube/bin/linux-x86-64 ustawić dostęp do skryptu sonar.sh przez komendę _chmod +x sonar.sh_.
5. Uruchomić SonarQube poprzez _./sonar.sh start_ lub _sudo systemctl start sonar_.
6. Aby zatrzymać SonarQube wystarczy zamienić start na stop. Komenda z _restart_ wyłączy i włączy SonarQube.
7. Na stronę wchodzi się pod adres [SonarQube](http://localhost:9000) (chwilę zaczekać, bo sonar nie odpowiada odrazu).

## Zwykły SonarQube - [Get Started In 2 Minutes](https://docs.sonarqube.org/latest/setup/get-started-2-minutes/)
1. Pobrać paczkę ze strony [źródła SonarQube](https://www.sonarqube.org/downloads/), wybraną wersję.
2. Rozpakować ją w dowolnym miejscu (może być /opt/sonarqube).
3. W folderze /sonarqube/bin/linux-x86-64 ustawić dostęp do skryptu sonar.sh przez komendę _chmod +x sonar.sh_.
4. Uruchomić SonarQube poprzez _./sonar.sh start_.
5. Na stronę wchodzi się pod adres [SonarQube](http://localhost:9000).
6. Zalogować się jako admin z takim samym hasłem.
7. Dodać projekt według wskazówek