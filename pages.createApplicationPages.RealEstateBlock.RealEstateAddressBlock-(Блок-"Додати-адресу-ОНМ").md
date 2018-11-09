# Поля
* **private WebElement cityField;** - поле "Населений пункт"
* **private WebElement cityNameListItem;** - элемент списка "Населений пункт" "м.Київ"
* **private WebElement streetField;** - поле "Вулиця"
* **private WebElement streetName;** - элемент списка "Вулиця" "Антоновича"
* **private WebElement buildingTypeList;** - поле "Тип"
* **private WebElement buildingListItem;** - элемент списка "Тип" "будинок"
* **private WebElement buildingNumber;** - поле "№" (дома)
* **private WebElement apartmentTypeField;** - поле "Тип номера"
* **private WebElement apartmentTypeItem;** - элемент списка "Тип номера" "квартира"
* **private WebElement apartmentNumber;** - поле "№" (квартира)
* **private WebElement okButton;** - кнопка "ОК"
***
# Методы
* **public void typeCityName(String city)** - ввести название города в поле "Населений пункт"
* **public void selectCity()** - выбрать город
* **public void enterStreet(String street)** - ввести название улицы в поле "Вулиця"
* **public void selectStreetName()** - выбрать улицу
* **public void enterBuildingType(String type)** - ввести тип в поле "Тип"
* **public void selectBuildingType()** - выбрать тип "будинок"
* **public void enterBuildingNumber(String number)** - ввести номер дома
* **public void enterApartmentType(String type)** - ввести тип номера поле "тип номера"
* **public void selectApartmentType()** - выбрать тип номера "квартира"
* **public void enterApartmentNumber(String number)** - ввести номер квартиры
* **public void clickOkButton()** - нажать кнопку "ОК"