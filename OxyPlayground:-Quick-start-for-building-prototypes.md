**OxyPlayground** - простой споосб начать прототипировать или разрабатывать игры на OxyEngine, а также самый простой способ в обучении API движка, так как он не содержит ничего лишнего, что могло бы затруднить понимание основ.

**[Исходный код урока](https://github.com/OxyTeam/WIki/Tutorials/oxyplayground-quick-start-for-building-prototypes/Sources)**

## Создание нового проекта

Чтобы создать новый проект, который можно было бы запустить в OxyPlayground, достаточно создать новую папку и поместить в нее файл `entry.py`. Данный файл - это входная точка в проект, именно ее запускает OxyPlayground когда открывает ваш проект.

Создайте пустой файл `entry.py` в только что созданной папке, назовем ее `HelloWorld`. Далее мы наполним его содержими.

Сейчас лучше проверить, что OxyPlayground исправно работает на пустом проекте.

## Запуск проекта

### Windows

Убедитесь что у вас **[[установлен .NET Framework 4.6.1+|Installing prerequisites#net-framework-windows]]** перед запуском.

Перетащите папку с проектом на **OxyPlayground.exe**.

Если вы предпочитаете работать с командной строкой, то выполните следующую команду:

`path/to/OxyPlayground.exe "path/to/project/folder"`

**(вы должны указать полный путь к OxyPlayground.exe, либо добавить папку где он расположен в переменную PATH)**

### Mac OS или Linux

Убедитесь что у вас **[[установлен Mono Runtime|Installing prerequisites#mono-linux-mac-os]]** перед запуском.

В поставку OxyPlayground входит Shell скрипт, который автоматически запускает OxyPlayground на платформе Mono.

Убедитесь что OxyPlaygrouund.sh является исполняемым (если нет, выполните `chmod +x /path/to/OxyPlayground.sh`), после чего запустите его, передав в качестве аргумента путь к папке с проектом:

`/path/to/OxyPlayground.sh "path/to/project/folder"`

---

_**Совет**: Вместо пути к папке с проектом вы можете использовать путь к `entry.py`, если вам так удобнее._

_**Совет**: Вы также можете указать относительный путь к папке или файлу `entry.py`._

Если вы все сделали правильно то увидите примерно такое окно:

![Окно с запущеным пустым проектом](https://github.com/OxyTeam/WIki/Tutorials/oxyplayground-quick-start-for-building-prototypes/Screenshots/1.png)

Если все же ничего не произошло, попробуйте запустить из-под Mono в режиме отладки:

`mono --debug /path/to/OxyPlayground.exe "path/to/project/folder"`

Чтобы увидеть текст ошибки.

## Hello, World!

Настало время написать простейшую игру, где картинка будет перемещаться по экрану стрелками на клавиатуре. Начнем с добавления картинки.

### Загрузка контента

Убедитесь что у вас **[[установлен MonoGame SDK|Installing prerequisites#monogame]]** перед запуском.

OxyEngine базируется на MonoGame и использует формат ресурсов MonoGame - `.xnb`. Для того, чтобы удобно "собирать" игровые ресурсы можно воспользоваться MonoGame Content Pipeline GUI. 

#### Windows

Запустите "MonoGame Pipeline" приложение используя поиск в меню Пуск.

По умолчанию он расположен по пути `C:\Program Files (x86)\MSBuild\MonoGame\v3.0\Tools\Pipeline.exe`

#### Mac OS и Linux

Выполните команду `mono /path/to/Pipeline.exe`

---

Если никаких ошибок не последовало, вы увидите следующее:

![MonoGame Pipeline](https://github.com/OxyTeam/WIki/Tutorials/oxyplayground-quick-start-for-building-prototypes/Screenshots/2.png)

Теперь необходимо создать файл .mgcb, который будет описывать как ваш контент нужно собирать (например какое сжатие текстур применить и так далее). Для этого откройте "File/New..." и выбрав расположение папки с проектом сохраните файл как "Content.mgcb" (либо любое другое удобное название).

После этого будет создан MonoGame Content Pipeline Project. Интерфейс интуитивно понятен, но давайте в качестве примера добавим текстуру.

Весь контент во всех уроках будет содержаться в папке Content, поэтому давайте ее создадим. После этого поместите любую понравившуюся вам картинку в папку Content. Структура проекта после этого должна выглядеть примерно так:
```
ProjectFolder
  Content
    image.png (как пример)
  Content.mgcb
  entry.py
```

Теперь нужно добавить эту картинку в MonoGame Pipeline. Для этого нажмите правой кнопкой по Content в левой части окна и выберете "Add/Existing item..." и укажите вашу картинку. В итоге окно будет выглядеть следующим образом:

![MonoGame Pipeline](https://github.com/OxyTeam/WIki/Tutorials/oxyplayground-quick-start-for-building-prototypes/Screenshots/3.png)

И последнее - необходимо собрать наши ассеты. Для этого достаточно нажать кнопку 