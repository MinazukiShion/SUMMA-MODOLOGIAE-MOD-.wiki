# 目录
- **卷〇：总论**
  1. 论MOD的本质
  2. 论开源的精神与版权意识
  3. 论MOD制作中可能遇到的困难
  4. 论Mod制作的基本工具
- **卷一：论代码结构与引擎原理**
  1. 论Mod的基础代码结构与全局代码结构
  2. 论Mod的资产包结构
  3. 论代码与资产的注册和引用
  4. 论资产包的调用
  5. 论引擎的功能与限制
- **卷二：论物体类代码的结构**
  1. 论物体与物体的类别
     - 1.0. 论物体的类别与作用
     - 1.1. 论单位
     - 1.2. 论基础建筑
     - 1.3. 论特殊建筑
     - 1.4. 论地图物件
     - 1.5. 论地形物件
     - 1.6. 论资源物品
     - 1.7. 论其他物品
  2. 论物体的属性
     - 2.0. 论基础的属性
     - 2.1. 论运动属性
     - 2.2. 论武器属性，护甲属性和炮塔属性
     - 2.3. 论模型的引用
     - 2.4. 论动画的引用
     - 2.5. 论语音的引用
     - 2.6. 论残骸与死亡
  3. 论属性修改器，触发器，lua代码和OCL列表
- **卷三：论交互类代码的结构**
  1. 论技能代码的结构
     - 1.1. 论主动技能
     - 1.2. 论被动技能
     - 1.3. 论魔导书
  2. 论指令代码的结构
     - 2.1. 论指令的结构
     - 2.2. 论指令集的结构
- **卷四：论系统类代码的结构**
  1. 论附着系统
  2. 论容器系统
     - 2.1. 论载具容器
     - 2.2. 论机场容器
     - 2.3. 论回收容器
     - 2.4. 论隧道与虫洞
  3. 论升级系统
     - 3.1. 论全局升级
     - 3.2. 论局部升级
  4. 论粒子系统
     - 4.1. 论粒子系统的结构
     - 4.2. 论粒子系统的调试与应用
- **卷五：论人机交互**
  1. 论UI的制作
     - 1.1. 论UI的素材类型
     - 1.2. 论UI的代码结构
  2. 论战役系统的修改
- **卷六：论资产的注册与全局的修改**
  1. 论贴图与模型的制作与注册
     - 1.1. 论贴图与模型的格式
     - 1.2. 论单位模型的制作
     - 1.3. 论模型贴图的制作
     - 1.4. 论模型的导出
     - 1.5. 论动画的制作
     - 1.6. 论动画的导出
     - 1.7. 论地面贴图
  2. 论音频资产的导入
     - 2.1. 论音频资产
     - 2.2. 论音乐资产
  3. 论着色器与渲染管线
     - 3.1. 论Scarpeo的作用
     - 3.2. 论着色器的作用
     - 3.3. 论着色器的修改与使用
  4. 论视频资产的导入
     - 4.1. 论视频资产的类型
     - 4.2. 论视频资产的使用
  5. 论全局修改
     - 5.1. 论阵营色的修改
     - 5.2. 论地面网格的修改
     - 5.3. 论语言与字体的修改
  6. 论AI的修改
     - 6.1. 论AI行为决策的组成
     - 6.2. 论修改开局类型
     - 6.3. 论修改单位类型
     - 6.4. 论新增阵营
- **卷七：补遗**
- **卷八：简论引擎注入**
- **卷九：论Mod的调试和错误排查**
  1. 论SDK的打包错误
  2. 论闪退错误
  3. 论溢出错误
- **卷十：简论地图的制作**
  1. 如何使用地图编辑器及地图制作教程
- **附录：全代码字典集**

# Index
- **Tomus Nullus: Introductio Generalis**
  1. De Natura Modulorum
  2. De Spiritu Apertionis Fontium et Conscientia Iuris Auctoris
  3. De Difficultatibus in Fabricatione Modulorum Possibilibus
  4. De Instrumentis Fundamentalibus Fabricationis Modulorum
- **Tomus Primus: De Structura Codicis et Principiis Machinae**
  1. De Structura Codicis Fundamentali et Globali Modulorum
  2. De Structura Fasciculorum Actorum Modulorum
  3. De Registratione et Citatione Codicis et Actorum
  4. De Vocatione Fasciculorum Actorum
  5. De Functionibus et Limitibus Machinae
- **Tomus Secundus: De Structura Codicis Classium Objectorum**
  1. De Objectis et Categoriis Objectorum
     - 1.0. De Categoriis et Functionibus Objectorum
     - 1.1. De Unitatibus
     - 1.2. De Aedificiis Fundamentalibus
     - 1.3. De Aedificiis Specialibus
     - 1.4. De Objectis Mappae
     - 1.5. De Objectis Terreni
     - 1.6. De Objectis Rerum Utilium
     - 1.7. De Aliis Objectis
  2. De Attributis Objectorum
     - 2.0. De Attributis Fundamentalibus
     - 2.1. De Attributis Motus
     - 2.2. De Attributis Armorum, Armaturae, et Turrium
     - 2.3. De Citatione Exemplarium
     - 2.4. De Citatione Animationum
     - 2.5. De Citatione Vocum
     - 2.6. De Reliquiis et Morte
  3. De Modificatoribus Attributorum, Triggeribus, Codice Lua, et Listis OCL
- **Tomus Tertius: De Structura Codicis Classium Interactionis**
  1. De Structura Codicis Peritiarum
     - 1.1. De Peritiis Activis
     - 1.2. De Peritiis Passivis
     - 1.3. De Libro Magico
  2. De Structura Codicis Mandatorum
     - 2.1. De Structura Mandatorum
     - 2.2. De Structura Collectionum Mandatorum
- **Tomus Quartus: De Structura Codicis Classium Systematum**
  1. De Systemate Adhaesionis
  2. De Systemate Continentium
     - 2.1. De Continentibus Vehiculorum
     - 2.2. De Continentibus Aeroportus
     - 2.3. De Continentibus Recuperationis
     - 2.4. De Tunnellis et Vermibus
  3. De Systemate Updationis
     - 3.1. De Updationibus Globalibus
     - 3.2. De Updationibus Localibus
  4. De Systemate Particularum
     - 4.1. De Structura Particularum
     - 4.2. De Debugging et Applicatione Systematis Particularum
- **Tomus Quintus: De Interactione Humana**
  1. De Fabricatione UI
     - 1.1. De Typis Materiarum UI
     - 1.2. De Structura Codicis UI
  2. De Modificatione Systematis Campanorum
- **Tomus Sextus: De Registro Actorum et Modificationibus Globalibus**
  1. De Fabricatione et Registratione Texturarum et Exemplarum
     - 1.1. De Formatis Texturarum et Exemplarum
     - 1.2. De Fabricatione Exemplarium Unitatum
     - 1.3. De Fabricatione Texturae Exemplarium
     - 1.4. De Exportatione Exemplarium
     - 1.5. De Fabricatione Animationum
     - 1.6. De Exportatione Animationum
     - 1.7. De Texturis Terrenis
  2. De Importatione Actorum Audio
     - 2.1. De Actorum Audio
     - 2.2. De Actorum Musicae
  3. De Shaderibus et Pipeline Renditionis
     - 3.1. De Functione Scarpone
     - 3.2. De Functione Shaderibus
     - 3.3. De Modificatione et Usu Shaderum
  4. De Importatione Actorum Video
     - 4.1. De Typis Actorum Video
     - 4.2. De Usu Actorum Video
  5. De Modificationibus Globalibus
     - 5.1. De Modificatione Coloris Factionum
     - 5.2. De Modificatione Reticuli Terreni
     - 5.3. De Modificatione Linguarum et Fontium
  6. De Modificatione AI
     - 6.1. De Compositione Decisionum Comportationis AI
     - 6.2. De Modificatione Typorum Initii
     - 6.3. De Modificatione Typorum Unitatum
     - 6.4. De Additione Factionum Novarum
- **Tomus Septimus: Supplementum**
- **Tomus Octavus: Brevis Disputatio de Iniectione Machinae**
- **Tomus Nonus: De Debugging et Investigatione Errorum**
  1. De Erroribus Compositionis SDK
  2. De Erroribus Crashing
  3. De Erroribus Overflow
- **Tomus Decimus: Brevis Disputatio de Fabricatione Mapparum**
  1. Quomodo Usus Editoris Mapparum et Tutorial Fabricationis Mapparum
- **Appendix: Collectio Dictionariorum Codicum Omnium**

# Оглавленіе
- **Томъ Нулѣвый: Общее Введеніе**
  1. О Естествѣ Модалъ
  2. О Дусѣ Открытія Источниковъ и Съвѣсти Права Автора
  3. О Трудностехъ Возможныхъ въ Създаниі Модалъ
  4. О Основныхъ Орудіяхъ Създаниія Модалъ
- **Томъ Първый: О Структурѣ Кодовъ и Принципехъ Механизма**
  1. О Основной и Глобальной Структурѣ Кодовъ Модалъ
  2. О Структурѣ Пакетовъ Активовъ Модалъ
  3. О Регистраціи и Ссылкахъ Кодовъ и Активовъ
  4. О Призываніи Пакетовъ Активовъ
  5. О Функціяхъ и Ограниченіяхъ Механизма
- **Томъ Вторый: О Структурѣ Кодовъ Классовъ Объектовъ**
  1. О Объектахъ и Категоріяхъ Объектовъ
     - 1.0. О Категоріяхъ и Дѣйствіяхъ Объектовъ
     - 1.1. О Единицахъ
     - 1.2. О Основныхъ Зданіяхъ
     - 1.3. О Особыхъ Зданіяхъ
     - 1.4. О Объектахъ Карты
     - 1.5. О Объектахъ Земли
     - 1.6. О Объектахъ Ресурсовъ
     - 1.7. О Прочихъ Объектахъ
  2. О Свойствахъ Объектовъ
     - 2.0. О Основныхъ Свойствахъ
     - 2.1. О Свойствахъ Движенія
     - 2.2. О Свойствахъ Оружія, Брони и Башенъ
     - 2.3. О Ссылкахъ Моделей
     - 2.4. О Ссылкахъ Анимацій
     - 2.5. О Ссылкахъ Гласовъ
     - 2.6. О Остаткахъ и Смерти
  3. О Модификаторахъ Свойствъ, Триггерахъ, Кодехъ Lua и Спискахъ OCL
- **Томъ Третій: О Структурѣ Кодовъ Классовъ Взаимодѣйствія**
  1. О Структурѣ Кодовъ Умѣній
     - 1.1. О Активныхъ Умѣніяхъ
     - 1.2. О Пассивныхъ Умѣніяхъ
     - 1.3. О Книзѣ Магической
  2. О Структурѣ Кодовъ Командъ
     - 2.1. О Структурѣ Командъ
     - 2.2. О Структурѣ Собраній Командъ
- **Томъ Четвертый: О Структурѣ Кодовъ Классовъ Системъ**
  1. О Системѣ Прикрепленія
  2. О Системѣ Контейнеровъ
     - 2.1. О Контейнерахъ Транспортныхъ
     - 2.2. О Контейнерахъ Аэродромныхъ
     - 2.3. О Контейнерахъ Восстановленія
     - 2.4. О Туннеляхъ и Червоточинахъ
  3. О Системѣ Обновленій
     - 3.1. О Глобальныхъ Обновленіяхъ
     - 3.2. О Локальныхъ Обновленіяхъ
  4. О Системѣ Частицъ
     - 4.1. О Структурѣ Системы Частицъ
     - 4.2. О Отладкѣ и Примѣненіи Системы Частицъ
- **Томъ Пятый: О Взаимодѣйствіи Человѣческомъ**
  1. О Създаниі UI
     - 1.1. О Типахъ Материаловъ UI
     - 1.2. О Структурѣ Кодовъ UI
  2. О Измѣненіи Системы Кампаній
- **Томъ Шестый: О Регистраціи Активовъ и Глобальныхъ Измѣненіяхъ**
  1. О Създаниі и Регистраціи Текстуръ и Моделей
     - 1.1. О Форматахъ Текстуръ и Моделей
     - 1.2. О Създаниі Моделей Единицъ
     - 1.3. О Създаниі Текстуръ Моделей
     - 1.4. О Экспортѣ Моделей
     - 1.5. О Създаниі Анимацій
     - 1.6. О Экспортѣ Анимацій
     - 1.7. О Текстурахъ Земныхъ
  2. О Импортѣ Аудиоактивовъ
     - 2.1. О Аудиоактивахъ
     - 2.2. О Музыкальныхъ Активахъ
  3. О Шейдерахъ и Линиі Рендеринга
     - 3.1. О Роли Scarpeo
     - 3.2. О Роли Шейдеровъ
     - 3.3. О Измѣненіи и Использованіи Шейдеровъ
  4. О Импортѣ Видеоактивовъ
     - 4.1. О Типахъ Видеоактивовъ
     - 4.2. О Использованіи Видеоактивовъ
  5. О Глобальныхъ Измѣненіяхъ
     - 5.1. О Измѣненіи Цвѣта Фракцій
     - 5.2. О Измѣненіи Сѣтки Земной
     - 5.3. О Измѣненіи Языковъ и Шрифтовъ
  6. О Измѣненіи AI
     - 6.1. О Составѣ Рѣшеній Поведенія AI
     - 6.2. О Измѣненіи Типовъ Начала
     - 6.3. О Измѣненіи Типовъ Единицъ
     - 6.4. О Добавленіи Новыхъ Фракцій
- **Томъ Седмый: Дополненіе**
- **Томъ Осмый: Краткое Разсужденіе о Внедреніи Механизма**
- **Томъ Девятый: Объ Отладкѣ и Изысканіи Ошибокъ**
  1. Объ Ошибкахъ Составленія SDK
  2. Объ Ошибкахъ Сбоя
  3. Объ Ошибкахъ Переполненія
- **Томъ Десятый: Краткое Разсужденіе о Създани Карти**
  1. Како Использовати Редакторъ Карти и Руководство по Създанию Карти
- **Приложеніе: Собраніе Словниковъ Всѣхъ Кодовъ**