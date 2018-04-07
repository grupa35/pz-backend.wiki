1. Zanim zaczniemy pracę nad własnym zadaniem należy zsynchronizować się ze zdalnym repo.
    1. mamy już jakieś zmiany na własnej gałęzi
        1. zapisujemy własne zmiany na stosie `git stash` lub w nowym commicie
            1. `git add .`
            2. `git commit`
        2. przełączamy się na **mastera** `git checkout master`
        3. pobieramy dane `git pull origin master`
        4. przełączamy sie na naszą gałąź `git checkout -` lub `git checkout <<nazwa>>`
        5. wprowadzamy zmiany z **mastera** na naszą gałąź `git rebase master`
        6. jeżeli dane były na stosie należy dodatkowo je z niego ściągnąć `git stash pop` 
        7. w trakcie mogą wystąpić konflikty (gdy ktoś edytował ten sam kod co my) wtedy jeżeli jesteśmy pewni intencji złączamy, a jeżeli nie niezbędny jest kontakt z autorem zmian

    2. chcemy dodać własną gałąź i rozpocząć nowe zadanie
        1. sprawdzamy czy jesteśmy na masterze `git status` i jeżeli nie przełączamy się na niego `git checkout master`
        2. pobieramy nowe zmiany z serwera `git pull origin master`
        3. tworzymy gałąź z jedoczesnym przełączeniem `git checkout -b <<nazwa>>`
2. W trakcie pracy commitujemy na bieżąco i przestrzegamy reguł dobrego commitera [o tych](https://github.com/trein/dev-best-practices/wiki/Git-Commit-Best-Practices)
3. Jeśli uznamy zadanie za wykonane należy jest wysłać na zdalne repozytorium
    1. robimy squash czyli wszystkie commity z naszej gałęzi złączamy w jeden i podsumowujemy odpowienim opisem `git rebase -i master` -> czytamy dokładnie komentarze w plikach
    2. wysyłamy takie zadanie na githuba `git push <<nazwa>>`, a jeżeli tej gałęzi jeszcze nie ma na serwerze dokładamy parametr `-u` żeby dodać śledzenie
4. Pull Request [url](https://help.github.com/articles/creating-a-pull-request/)
    1. na githubie szukamy naszej gałęzi i tworzymy pull request
    2. dodajem do code review przynajmniej 2 osoby
    3. możemy złączyć się z masterem dopiero gdy 2 osoby go zaakceptują
    4. **wielki finał - merge do mastera**

#### Reszte komend zna wujek google