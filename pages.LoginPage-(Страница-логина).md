# Поля
* **private final String LOGIN** - логин для авторизации 
* **private final String PASSWORD** - пароль ля авторизации
* **private final String URL** - адрес сайта
*** 
* **private WebElement loginField**- поле ввода логина
* **private WebElement passwordField** - поле ввода пароля
* **private WebElement confirmationButton** - кнопка "Увійти"
***
# Методы
* **public void openLoginPage()** - открыть страницу логина
* **public void enterLogin()** - ввести логин
* **public void enterPassword()** - ввести пароль
* **public void pressConfirmationButtn()** - нажать кнопку "Увійти"
* **public void enterKeyInformation()** - ввести пароль к ключу*

*Пароль к ключу вводится после появления окна для выбора ключа. Используется Robot.class 


