# [Отчет по курсовой работе](https://github.com/stankin/design-1/wiki/list-idb-16-07) по курсу "Проектирование информационных систем"
# Выполнил студент группы [ИДБ-16-07](https://github.com/stankin/design-1/wiki/list-idb-16-07)  Чебыкин Г.Н.

## Тема ВКР: "Разработка и реализация виртуального 3D тура".
* Объект исследований: МГТУ "Станкин". 

* Предмет исследований: Материалы для создания виртуального тура. 

* Точка зрения: владелец

* Процессы верхнего уровня:

A1 Создание 360 фотографий
<br>
A2 Реализация 3D тура
<br>
A3 Эксплуатация 3D тура
<br>
A4 Завершение эксплуатации
* <b>Точка зрения </b> - Владелец


[IDEF0-диаграмма в формате .rsf](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/VKR.rsf)
 * IDEF0-диаграмма в развернутом виде:
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/model.png)

* Диаграмма IDEF0 - декомпозиция А0 в А1, А2, А3 и А4
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/model(1).png)

* Диаграмма IDEF0 - декомпозиция А1 в А11, А12 и А13
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/model(2).png)

* Диаграмма IDEF0 - декомпозиция А2 в А21, А22, А23 и А24
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/model(3).png)

* Диаграмма IDEF0 - декомпозиция А3 в А31, А32, А33, А34 и А35
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/model(5).png)

* Диаграмма IDEF0 - декомпозиция А4 в А41, А42, А43 и А44
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/model(6).png)


* Декомпозиция автоматизируемых блоков до DFD

DFD для блока А23:
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Ramus/model(4).png)


* Завершение идентификации всех потоков
ERD для всех потоков: [код](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Flow.txt)
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/flow.png)

* Завершение идентификации всех ролей:
ERD для всех потоков: [код](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Role.txt)
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/role.png)

* Завершение идентификации всех экранных форм:
ERD для всех потоков: [код](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Modules.txt)
![none](https://github.com/GermanChebykin/GermanChebykin.github.io/blob/master/%D0%9A%D1%83%D1%80%D1%81%D0%B0%D1%87/Modules.png)


* Анализ показателей модели

Допустим, что средние потери времени для просмотра университета до автоматизации примерно составляли 8 часов, а после – 0,5 часа, т.е. время работы с заявкой уменьшилось с 8 часов до 0,5 часов. Соответственно, количество времени, затрачиваемого на просмотр университета, сократилось в 16 раз.
<br>
Расчет долгосрочной экономии времени от реализации проекта: при количестве студентов 10 человек, при прогулки по университету продолжительностью 8 часов, ежемесячная экономия времени составит 8/8 * 10 = 10 чел/мес.
<br>
Расчет дополнительно выполненных виртуальных прогулок за счет экономии времени: после автоматизации время, затрачиваемое на тур по университету, сократилось в 16 раз, т.к. смена равна 8 часам, делаем вывод, что появилось 7,5 «свободных» часов. За эти 7,5 часов один студент может выполнить еще 15 прогулок по университету. Для всех студентов получается следующий результат: 10*15 = 150 дополнительных виртуальных прогулок в день за счет экономии времени.


* Определение числовых показателей для трудозатрат на разработку
<table border="1">
<caption>Определение числа и сложности функциональных точек для модулей и хранилищ</caption>
<tr>
<th>Номер</th>	
<th>Наименование</th>
<th>Форм</th>
<th>Данных</th>
<th>UFP</th>
</tr>
<tr><td>А0</td><td>Деятельность организации по подбору персонала в области IT сектора</td><td></td><td></td><td></td></tr>
<tr><td>А1</td><td>Поступление на найм IT-персонала</td><td>2</td><td>1</td><td>15</td></tr>
<tr><td>А2</td><td>Продвижение вакансии</td><td>3</td><td>1</td><td>19</td></tr>
<tr><td>А3</td><td>Поиск подходящего кандидата</td><td>2</td><td>2</td><td>22</td></tr>
<tr><td>А4</td><td>Оценка работы сотрудников</td><td>0</td><td>0</td><td>0</td></tr>
<tr><td> </td><td> </td><td> </td><td> </td><td>56</td></tr>  
</table>

<table border="1">
<caption>Расчет сложности разработки методом FPA/IFPUG</caption>
<tr><td>VAF:</td><td>1,35</td></tr>
<tr><td>UFP:</td><td>56</td></tr>
<tr><td>DFP:</td><td>76</td></tr>
<tr><td>SLOC:</td><td>3780</td></tr>
<tr><td>KLOC:</td><td>4</td></tr>
</table>

<table border="1">
<caption>Расчет трудозатрат на разработку «с нуля» методом COCOMO II</caption>
<tr><td>SF:</td><td>18,97</td></tr>
<tr><td>E:</td><td>1,10</td></tr>
<tr><td>EM:</td><td>1,00</td></tr>
<tr><td>PM:</td><td>13 ч/мес</td></tr>
<tr><td>TDEV:</td><td>8 мес</td></tr>
</table>

