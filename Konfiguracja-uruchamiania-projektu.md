### Konfiguracja środowiska
Zakładam, że już jest skonfigurowany tomcat i java 9, a jak nie odsyłam do [instrukcji](https://github.com/grupa35/wiki/blob/master/konfiguracja-intellij.md), a także git według starej [instrukcji](https://github.com/grupa35/wiki/blob/master/git-start.md) wraz z ssh

1. Ściągamy nasze repo `git clone git@github.com:grupa35/pz-backend.git`
2. Uruchamiamy intellij i importujemy projekt wybierając plik **build.gradle** w folderze projektu
3. W oknie konfiguracji
   1. zaznaczamy **use-autoimport**
   2. gradle jvm -> dodajemy ścieżkę do zainstalowanego jdk
   3. ok
4. Teraz trzeba skonfigurować zewnętrznego tomcata, inaczej projekt uruchomi się na wbudowanym 
    1. na oknie głównym run -> edit configurations -> zielony plus -> szukamy tomcat -> local
    2. nazywamy go shopgen-tomcat
    3. przechodzimy do zakładki deployment i dodajemy artifact  pz-backend....war
    4. wracamy na zakładkę server i `on update action -> hotswap`, `on frame deactivation -> hotswap`
    5. reszta ustawień powinna zostać domyślna
    6. można teraz uruchomić serwer

