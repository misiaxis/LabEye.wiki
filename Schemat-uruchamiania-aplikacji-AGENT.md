Program AGENT uruchamia okno "Welcome.xaml" które odpowiedzialne jest za rozpoznanie czy w lokalizacji z aplikacją występuje plik konfiguracyjny

Jeśli odnaleziono plik konfiguracyjny to aplikacja przejdzie do "zalogowania" użytkownika ("SignInWindow.xaml", jeśli pliku konfiguracyjnego nie będzie w danej lokalizacji uruchomiony zostanie konfigurator "SettingsWindow.xaml"

Po zalogowaniu się aplikacja zminimalizuje się do paska a w nowym wątku zostanie uruchomiona metoda DataCollecter.Run która odpowiedzialna jest za zbieranie danych

Z kolei po przeprowadzeniu konfiguracji aplikacja zamknie się całkowicie ponieważ prawdopodobnie osoba konfigurująca stanowisko nie będzie chciała pracować jako użytkonik aplikacji agenta