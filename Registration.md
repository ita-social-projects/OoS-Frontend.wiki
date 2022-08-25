![Registration](https://user-images.githubusercontent.com/12609814/186648034-3ffe4f3e-e836-47d1-918e-a6b625121568.png)

**Емейл**

Default: empty with grey text "email@companyname.com"

Required: yes

Unique: yes

Length : 6 (with all symbols ". - _" and "@") - 256

Validation mask : [login]@[domain].[ext]

Allowed characters: [A-Z a-z 0-9 ]

Invalid characters: Cyrillic characters, and these not specified in Allowed characters and space

Error message:

Text:

"Перевірте дані email має складатися мінімум з 6-ти символів латиниці A-Z a-z та цифр 0-9 наприклад "email@companyname.com"

Empty login field:
Error message:
"Потрібна електронна адреса"

**Пароль** 


**Error while creating:** on clicking button "Зареєструватися"

[Service message displayed in the header of the screen]

Помилка! Пароль має складатися мінімум з 8-ми символів, із них одна головна літера, цифри та спецсимволи (!@#$%&*)

**Error while login:** on clicking the button "Увійти"

[Service message displayed under the field highlighted red color]

Невірно введено пароль

**If empty while login** on clicking the button "Увійти"

[Service message displayed under the field highlighted red color]

Необхідно ввести пароль



***

![Registration2](https://user-images.githubusercontent.com/12609814/186648045-6a7b7ec8-1bf1-4028-a08d-87bad2f82902.png)

**Прізвище**- required, minLength=1, maxLength=60, (кирилиця та символи ( ' - ) )

**Ім*я** - required, minLength=1, maxLength=60, (кирилиця та символи ( ' - ) )

**По Батькові** - non-required, minLength=1, maxLength=60, (кирилиця та символи ( ' - ) )

**Телефон** - required, тільки цифри

**Стать** - required (by default: чоловіча)

**Емейл** - required 

Default: empty with grey text "email@companyname.com"

Required: yes, marked with a red asterisk

Unique: yes

Length : 6 (with all symbols ". - _" and "@") - 256

Validation mask : [login]@[domain].[ext]

Allowed characters: [A-Z a-z 0-9 ]

Invalid characters: Cyrillic characters, and these not specified in Allowed characters and space

Error message:

Text:

"Перевірте дані email має складатися мінімум з 6-ти символів латиниці A-Z a-z та цифр 0-9 наприклад "email@companyname.com"

Empty login field:

Error message:

"Потрібна електронна адреса"

**Пароль** - required

**Error while creating:** on clicking button "Зареєструватися"

[Service message displayed in the header of the screen]

Помилка! Пароль має складатися мінімум з 8-ми символів, із них одна головна літера, цифри та спецсимволи (!@#$%&*)

**Error while login:** on clicking the button "Увійти"

[Service message displayed under the field highlighted red color]

Невірно введено пароль

**If empty while login** on clicking the button "Увійти"

[Service message displayed under the field highlighted red color]

Необхідно ввести пароль

**Повторити пароль** - required, minLength=8, maxLength=60,[A-Z a-z 0-9 ],(!@#$%&*)

<img width="412" alt="__________________________2022-08-25____16 19 50" src="https://user-images.githubusercontent.com/12609814/186676029-d6d0e07a-3fca-423a-9f8a-50e678a71f8c.png">


***


![Registration3](https://user-images.githubusercontent.com/12609814/186648050-7e5087f2-b56e-4814-8470-f53d56527c13.png)

***

![Registration4](https://user-images.githubusercontent.com/12609814/186648056-77d991b7-7e94-41ab-a05a-d87474274dc1.png)

Error while resetting password: on clicking button "Відновити пароль"

[Service message displayed under the field highlighted red color]

Вказаний емейл не знайдено. Перевірте будь ласка правильність введення


***

![Registration5](https://user-images.githubusercontent.com/12609814/186648066-be248ce7-e329-4979-a92f-fa3f846b5e8b.png)
