### Види валідації:
1) required
2) Валідація для імен (кирилиця та символи ( ' - ) )
3) Тільки кирилиця, якщо букви (для адреси)
4) емейл (це є внутрішня стандартизована валідація, що передбачає максимальну довжину 74 символи, знак @ та мінімум один символ після нього)
5) максимальна та мінімальна довжина
6) формат дати

### Повідомлення про помилку:
1) Це поле є обов'язковим.
2) Перевірте введені дані. Використовуйте, будь ласка, тільки кирилицю.
3) Перевірте введені дані, використовуйте будь-ласка тільки кирилицю та символи ( ' - )
4) Будь-ласка, введіть правильну електронну адресу.
5) Це поле має містити від {{ minCharachters }} до {{ maxCharachters }} символів.
6) Перевірте введені данні. Використовуйте "ДД/ММ/РРРР" формат. Наприклад "20/10/2010".

##  Створити Надавача

1. **Форма властності** - required
2. **Тип організації** - required
3. **Повна назва** - required, minLength=1, maxLength=60
4. **Скорочена назва** - required, minLength=1, maxLength=60
5. **Піб Керівника**  - required, minLength=1, maxLength=60, (кирилиця та символи ( ' - ) )
6. **Дата народження керівника**  - required, ДД/ММ/РРРР
7. _**ЄДРПОУ чи ІПН** - required, minLength=8, maxLength=10
8. **Емейл**- required, формат емейлу
9. **Телефон**- required, тільки цифри, [міжнародний формат](https://en.wikipedia.org/wiki/E.164)
10. **Вебсайт**- maxLength=256
11. **Фейсбук**- maxLength=256
12. **Інстаграм**- maxLength=256
13. **Засновник**- required, minLength=1, maxLength=60,(кирилиця та символи ( ' - ) )
14. **Область**- required, minLength=1, maxLength=60, кирилиця (Аналогічно 19)
15. **Місто**- required,  minLength=1, maxLength=60, кирилиця (Аналогічно 20)
16. **Райони** - required,  minLength=1, maxLength=60, кирилиця (Аналогічно 21)
17. **Вулиця**- required,  minLength=1, maxLength=60, кирилиця (Аналогічно 22)
18. **Будинок**- required,  minLength=1, maxLength=60, кирилиця(Аналогічно 23)
24. **Статус** - нема валідації, по дефолту ставиться працює
25. **Тип Закладу** - required
26. **Опис** - required, minLength=3, maxLength=2000
27. **Назва розділу** - required, minLength=3, maxLength=100
![image](https://user-images.githubusercontent.com/27493959/168294306-81d72c5d-a4a5-4fdc-bb01-7f62c109b614.png)

## Додати дитину
1. **Прізвище**  - required, minLength=1, maxLength=60 (кирилиця та символи ( ' - ) )
2. **Ім*я**  - required, minLength=1, maxLength=60 (кирилиця та символи ( ' - ) )
3. **По Батькові** - required, minLength=1, maxLength=60 (кирилиця та символи ( ' - ) )
4. **Дата народження**  - required, ДД/ММ/РРРР
5. **Стать**- required
6. **Соціальна група** - нема валідації, по дефолту ставиться відсутня
7. **Місце проживання** - maxLength=256, (кирилиця та символи ( ' - ) )
8. **Місце навчання** - maxLength=256
9. _**Свідотство** -minLength=10, maxLength=30

![image](https://user-images.githubusercontent.com/27493959/168294495-4aaa9ffb-030b-4bd1-b024-732ebcb944b9.png)

## Створити гурток
1. **Назва** - required, minLength=1, maxLength=60
2. **Телефон**- required, тільки цифри
3. **Емейл**- required, формат емейлу
4. **Вебсайт**- maxLength=256
5. **Фейсбук**- maxLength=256
6. **Інстаграм**- maxLength=256
7. **Вік**- required, тільки цифри
8. **Дні Години** - required (формат автоматично буде правильний)
9. **Ціна**- required, тільки цифри
10. **Опис**- - required, minLength=3, maxLength=500
11. **Директор (the director was removed)**  - required, minLength=1, maxLength=60, (кирилиця та символи ( ' - ) )
12. **ООП** - maxLength=256
13. **Категорії**- required, автоматично правильнйи формат
14. **Ключові слова**- required, макс кількість 5
15. **Місто**- required,  minLength=1, maxLength=60, кирилиця кирилиця 
16. **Вулиця**- required,  minLength=1, maxLength=60, кирилиця кирилиця 
17. **Будинок**- required,  minLength=1, maxLength=15, кирилиця, кирилиця 
Вчителі:
18. **Прізвище**  - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
19. **Ім*я**  - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
20. **По Батькові** - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
21. **Дата народження**  - required, ДД/ММ/РРРР
22. **Опис** - required, minLength=3, maxLength=300
![image](https://user-images.githubusercontent.com/27493959/168291504-58424319-af2d-44fe-a95e-31bbc138e036.png)

## Додати адміністратора гуртка/заступника директора
1. **Прізвище**  - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
2. **Ім*я**  - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
3. **По Батькові** - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
4. **Телефон**- required, тільки цифри
5. **Емейл**- required, формат емейлу
![image](https://user-images.githubusercontent.com/27493959/168293530-cac644a3-0390-43c0-aadf-ad4d5154fc33.png)

## Редагування власної інформації
1. **Прізвище**  - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
2. **Ім*я**  - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
3. **По Батькові** - required, minLength=1, maxLength=60,  (кирилиця та символи ( ' - ) )
4. **Телефон** - required, тільки цифри
![image](https://user-images.githubusercontent.com/27493959/168295391-5eca6a4c-3988-4887-b907-94aa36cf65b3.png)

## Створення посади
![New Position](https://github.com/user-attachments/assets/199d5b21-1c9a-4e9f-8309-b0ca4372a6eb)

1. **Повна назва** – required, minLength=3, maxLength=120
2. **Коротка назва** – required, minLength=1, maxLength=60
3. **Назва в родовому відмінку** – required, minLength=1, maxLength=60
4. **Опис** – required, minLength=3, maxLength=500
5. **Відкрито у відділенні** – required, minLength=1, maxLength=60
6. **Загальна кількість місць в групі** – required, число від 1 до 100000
7. **Ставка (раніше "Рейтинг")** – required, число від 1 до 1000000
8. **Заробітна плата** – required, число від 1 до 1000000
9. **Тип за класифікатором** – required, minLength=1, maxLength=100



