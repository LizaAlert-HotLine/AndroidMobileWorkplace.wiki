Это подсказка для новичков, никаких специальных требований здесь нет. 

Для работы в Eclipse шаги могут быть такими:

1- Сделать [fork](https://help.github.com/articles/fork-a-repo) репозитория. 

 2. Сделать [clone](https://help.github.com/articles/fetching-a-remote) репозитория на рабочую машину. 

3. Запустить Eclipse, при необходимости выбрать workspace. 

4. File -> New Project…

Android -> Android Project from Existing Code -> Next

Browse… -> Выбираете каталог, который было создан в процессе clone -> Finish

После этого в Eclipse должен появиться проект с андроидным приложением. Проект еще не собирается. 

5. Аналогично добавляете еще два проекта из исходников, которые прилагаются к Android SDK и находятся в каталогах
- PATH_TO_SDK/extras/android/support/v4/src
- PATH_TO_SDK/extras/android/support/v7/appcompat

6. Для каждого из этих двух проектов убеждаетесь, что в свойствах стоит галка "Is library": 

Клик правой кнопкой на проекте в Package Explorer -> Properties.

В открывшемся окне в левом табе Android -> в правом табе галка "Is Library" доолжна стоять (если нет - поставить) -> Ok

7. Клик правой кнопкой в Package Explorer на первом созданном проекте (с исходниками приложения) -> Properties

В открывшемся окне в левом табе Android -> в правом табе Add… и последовательно добавляем 2 библиотеке, добавленные на шаге 5 -> Ok

После этого приложение должно собраться. 

8. Клик правой кнопкой в Package Explorer на первом созданном проекте (с исходниками приложения) -> Run as -> Android application
