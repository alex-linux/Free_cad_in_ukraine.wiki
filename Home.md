Це основна довідкова частина для новачків у FreeCAD.

FreeCAD постійно розвивається, тому інформація може бути відсутня або застаріла. Якщо ви не можете знайти потрібну інформацію, не соромтеся запитати на [https://forum.freecadweb.org форумі FreeCAD].

Якщо ви хочете зробити внесок у FreeCAD, будь ласка, [[пожертвуйте|пожертвуйте]] та перегляньте сторінку [[Help_FreeCAD|Довідка FreeCAD]], щоб дізнатися про інші способи зробити внесок. Якщо ви бажаєте редагувати цю вікі, подайте запит на обліковий запис вікі з правами редактора [https://forum.freecadweb.org/viewtopic.php?f=21&t=6830 на форумі] та прочитайте [[WikiPages|WikiPages ]] для загальних вказівок, яких слід дотримуватися.
Якщо ви хочете дізнатися, як розпочався FreeCAD кілька років тому, відвідайте сторінку [[Історія|Історія]].

## Використання FreeCAD

### Вступ

* [[Про FreeCAD|Огляд програми]]: загальний огляд FreeCAD
* Встановлення: як встановити FreeCAD на [[Installing_on_Windows|Windows]], [[Встановлення на Linux|Linux]] і [[Installing_on_Mac|Mac]]
* [[Installing Helpfile|Встановлення файлів довідки]]: як встановити офлайн-документацію, яка базується на цій вікі.
* [[Installing_additional_components|Встановлення додаткових компонентів]]: як встановити додаткові сторонні компоненти, які можуть працювати разом із FreeCAD.
* [[Початок роботи|Початок роботи]]: короткий огляд доступних інструментів
* [[Frequently_asked_questions|FAQ]]: поширені запитання
* [[Навчальні посібники|Навчальні посібники]], що охоплюють різні частини FreeCAD

### Міграція з іншого програмного забезпечення?

* [[Обхідні шляхи|Обхідні шляхи]]
* [[Migrating_to_FreeCAD_from_Fusion360|Міграція на FreeCAD з Fusion360]]
* [[Migrating_to_FreeCAD_from_OnShape|Міграція на FreeCAD з OnShape]]
* [[Migrating_to_FreeCAD_from_SolidWorks|Міграція на FreeCAD із SolidWorks]]
* [[Migrating_to_FreeCAD_from_Revit|Міграція на FreeCAD з Revit]]
* [https://yorik.uncreated.net/blog/2020-010-freecad-bim-guide Посібник з міграції FreeCAD BIM]
* [[BIM_application_compatibility_table|Таблиця сумісності програм BIM]]

### Основне застосування

* [[Interface|Інтерфейс]]: інтерфейс FreeCAD складається з різних графічних елементів на екрані, включаючи [[3D_view|3D-вид]], [[Tree_view|перегляд дерева]], [[Property_editor|редактор властивостей ]], [[Task_panel|панель завдань]] і [[Python_console|консоль Python]].
* [[Mouse_navigation|Навігація за допомогою миші]]: різні типи використання миші або трекпада для навігації в 3D-перегляді.
* [[Selection_methods|Методи вибору]]: різні методи вибору об’єктів у програмному забезпеченні.
* [[Object_name|Назва об’єктів]]: об’єкти FreeCAD мають {{incode|Name}} лише для читання, яке унікально ідентифікує їх, і {{incode|Label}}, яке можна редагувати користувачеві.
* [[Preferences_Editor|Редактор налаштувань]]: система, яка дозволяє керувати багатьма властивостями базової системи та окремих робочих місць.
* [[Import_Export|Формати файлів]]: різні формати файлів, які FreeCAD може читати та записувати.

### Верстаки

[[Workbenches|Верстаки]] — це набори інструментів, які використовуються для виконання певних завдань. Це базові верстаки, які постачаються з кожною інсталяцією FreeCAD:

<!--Будь ласка, тримайте цей список узгодженим з Online_Help_Toc і Workbenches-->
![test image size](https://wiki.freecadweb.org/images/0/06/Freecad.svg){:height="32px" width="32px"}

* ![image](https://wiki.freecadweb.org/images/0/06/Freecad.svg|32x32) [[Std_Base|Стандартні інструменти]]. Ці команди та інструменти присутні у всіх верстаках.

* [[https://wiki.freecadweb.org/images/9/99/Workbench_Arch.svg|16px]] [[Arch_Workbench|Arch Workbench]] для роботи з архітектурними елементами.

* [[https://wiki.freecadweb.org/images/9/91/Workbench_Draft.svg|32px]] [[Draft_Workbench|Draft Workbench]] містить 2D інструменти та базові 2D і 3D операції CAD.

* [[https://wiki.freecadweb.org/images/9/91/Workbench_FEM.svg|32px]] [[FEM_Workbench|FEM Workbench]] забезпечує робочий процес аналізу кінцевих елементів (FEA).

* [[https://wiki.freecadweb.org/images/9/91/Workbench_Image.svg|32px]] [[Image_Workbench|Image Workbench]] для роботи з растровими зображеннями.

* [[https://wiki.freecadweb.org/images/9/91/Workbench_Inspection.svg|32px]] [[Inspection_Workbench|Inspection Workbench]] створено, щоб надати вам спеціальні інструменти для перевірки форм. Він ще в розробці.

* [[Image:Workbench_Mesh.svg|32px]] [[Mesh_Workbench|Mesh Workbench]] для роботи з трикутними сітками.

* [[Image:Workbench_OpenSCAD.svg|32px]] [[OpenSCAD_Workbench|OpenSCAD Workbench]] для взаємодії з OpenSCAD і відновлення історії моделей [[Constructive_solid_geometry|конструктивної суцільної геометрії]] (CSG).

* [[Image:Workbench_Part.svg|32px]] [[Part_Workbench|Part Workbench]] для роботи з деталями САПР.

* [[Image:Workbench_PartDesign.svg|32px]] [[PartDesign_Workbench|Part Design Workbench]] для створення форм деталей із ескізів.

* [[Image:Workbench_Path.svg|32px]] [[Path_Workbench|Path Workbench]] використовується для створення інструкцій G-коду. Він ще в розробці.

* [[Image:Workbench_Points.svg|32px]] [[Points_Workbench|Points Workbench]] для роботи з хмарами точок.

* [[Image:Workbench_Raytracing.svg|32px]] [[Raytracing_Workbench|Raytracing Workbench]] для роботи з трасуванням променів (рендерінгом).

* [[Image:Workbench_Reverse_Engineering.svg|32px]] [[Reverse_Engineering_Workbench|Reverse Engineering Workbench]] призначений для надання спеціальних інструментів для перетворення форм/твердих тіл/сіток у параметричні функції, сумісні з FreeCAD. Він ще в розробці.

* [[Image:Workbench_Robot.svg|32px]] [[Robot_Workbench|Робот Верстак]] для вивчення рухів робота.

* [[Image:Workbench_Sketcher.svg|32px]] [[Sketcher_Workbench|Sketcher Workbench]] для роботи з геометрично обмеженими ескізами.

* [[Image:Workbench_Spreadsheet.svg|32px]] [[Spreadsheet_Workbench|Spreadsheet Workbench]] для створення та обробки даних електронної таблиці.

* [[Image:Workbench_Start.svg|32px]] [[Start_Workbench|Start Center Workbench]] дозволяє швидко перейти до однієї з найпоширеніших робочиханчі.

* [[Image:Workbench_Surface.svg|32px]] [[Surface_Workbench|Surface Workbench]] надає інструменти для створення та зміни поверхонь. Це схоже на опцію [[Part_Builder|Part Builder]] Face from edges.

* [[Image:Workbench_TechDraw.svg|32px]] [[TechDraw_Workbench|TechDraw Workbench]] для створення технічних креслень із 3D-моделей. Він є наступником [[Drawing_Workbench|Малювального верстака]].

* [[Image:Workbench_Test.svg|32px]] [[Testing|Test Framework Workbench]] призначений для налагодження FreeCAD.

* [[Image:Workbench_Web.svg|32px]] [[Web_Workbench|Web Workbench]] надає вам вікно браузера замість [[3D view|3D view]] у FreeCAD.

### Макроси

[[Макроси|Макроси]] — це відносно невеликі фрагменти коду [[Python|Python]], які виконують просте або складне завдання, недоступне в базовій системі FreeCAD.

Досвідчені користувачі написали різноманітні [[макроси|макроси]], щоб розширити можливості FreeCAD.

Починаючи з FreeCAD 0.17, багато макросів можна встановити за допомогою [[Std_AddonMgr|Addon Manager]]. Список макросів див. на сторінці [[Macros_recipes|Рецепти макросів]]. Для встановлення вручну див. [[How_to_install_macros|Як встановити макроси]].

### Зовнішні верстаки

Коли багато макросів або функцій розроблено разом і організовано в панелях інструментів і меню, вони можуть стати новим робочим столом.

[[External_workbenches|Зовнішні робочі місця]] — це набори функцій, які не є частиною базової системи FreeCAD, зазвичай розроблені досвідченими користувачами та призначені для певних потреб.

Починаючи з FreeCAD 0.17, багато робочих місць можна встановити за допомогою [[Std_AddonMgr|Addon Manager]]. Для встановлення вручну див. [[How_to_install_additional_workbenches|Як встановити додаткові робочі місця]].

## Довідка

* [[List_of_Commands|Довідка щодо команд]]: повний список доступних команд FreeCAD.

## Онлайн довідка

<!-- Щоб завантажити онлайн-довідку у FreeCAD, вам потрібно встановити відповідну URL-адресу в [[Редактор налаштувань|Редактор налаштувань]] FreeCAD. Наразі правильна URL-адреса має вказувати на цю сторінку. Це означає, що вам потрібно встановити:
 [http://juergen-riegel.net/FreeCAD/Docu/index.php/User_hub http://juergen-riegel.net/FreeCAD/Docu/index.php/User_hub]
-->

Це офіційна онлайн-довідка FreeCAD. Будь ласка, зверніть увагу, що вся онлайн-довідкова система зараз переробляється. Він використовуватиметься для створення файлу .CHM, який буде розповсюджуватися разом із двійковими пакетами FreeCAD. На даний момент онлайн-довідка підсумовує деякі з найбільш повних розділів цієї вікі.
* [[Online Help Toc|Онлайн-довідкова система - Зміст]]

## Більше

* [[Power_users_hub|Центр досвідчених користувачів]] — це те місце, куди ви бажаєте побачити розширене використання FreeCAD
* [[FreeCAD_Community_Portal|Портал спільноти FreeCAD]] містить список проектів, створених членами спільноти FreeCAD.
* Не розумієте термін або фразу, яка використовується у FreeCAD? Спробуйте сторінку [[Глосарій|Глосарій]].


{{Userdocnavi{{#translation:}}}}
[[Категорія:Хаби{{#translation:}}]]
anchi.

* [[Image:Workbench_Surface.svg|32px]] [[Surface_Workbench|Surface Workbench]]
