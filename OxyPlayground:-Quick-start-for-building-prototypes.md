**OxyPlayground** - простой споосб начать прототипировать или разрабатывать игры на OxyEngine, а также самый простой способ в обучении API движка, так как он не содержит ничего лишнего, что могло бы затруднить понимание основ.

**[Исходный код урока](https://github.com/OxyTeam/WIki/tree/master/Tutorials/oxyplayground-quick-start-for-building-prototypes/Sources)**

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

![Окно с запущеным пустым проектом](https://github.com/OxyTeam/WIki/tree/master/Tutorials/oxyplayground-quick-start-for-building-prototypes/Screenshots/1.png)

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

![MonoGame Pipeline](https://github.com/OxyTeam/WIki/tree/master/Tutorials/oxyplayground-quick-start-for-building-prototypes/Screenshots/2.png)

Весь контент во всех уроках будет содержаться в папке Content, поэтому давайте ее создадим. 

Теперь необходимо создать файл .mgcb, который будет описывать как ваш контент нужно собирать (например какое сжатие текстур применить и так далее). Для этого выберете "File/New..." и выбрав расположение папки Content в проекте сохраните файл как "Content.mgcb" (либо любое другое удобное название).

После этого будет создан MonoGame Content Pipeline Project. Давайте добавим текстуру.

Поместите любую понравившуюся вам картинку в папку Content. Структура проекта после этого должна выглядеть примерно так:
```
ProjectFolder
  Content
    Content.mgcb
    image.png (как пример)
  entry.py
```

Теперь нужно добавить эту картинку в MonoGame Pipeline. Для этого нажмите правой кнопкой по Content в левой части окна и выберете "Add/Existing item..." и укажите вашу картинку. В итоге окно будет выглядеть следующим образом:

![MonoGame Pipeline](https://github.com/OxyTeam/WIki/tree/master/Tutorials/oxyplayground-quick-start-for-building-prototypes/Screenshots/3.png)

Чтобы было удобнее, замените в свойствах Content (снизу слева) свойство OutputDit на `../Content`. Это позволит компилировать ваш контент в ту же папку.

И последнее - необходимо собрать наши ассеты. Для этого достаточно выбрать "Build/Build" или нажать F6.
Если все прошло успешно, правая часть окна покажет успешный статус сборки, а в папке Content появится `image.xnb` файл, который является собраным `image.png`.

Это все необходимые приготовления для того, чтобы написать первый проект на OxyPlayground.

### Пишем код

Откройте любым удобным редактором файл `entry.py` и введите туда следующий код: (мы разберем его ниже)

```python
from OxyEngine import *

content = {}


def onLoad(sender, args):
    content['image'] = Oxy.Resources.LoadTexture('Content/image')


def onDraw(sender, args):
    Oxy.Graphics.Draw(content['image'], 50, 50)


Oxy.Events.Global.StartListening("load", onLoad)
Oxy.Events.Global.StartListening("draw", onDraw)
```

Сохраните и запустите проект. Если вы все сделали правильно, то вы увидите следующее:

![Hello, World!](https://github.com/OxyTeam/WIki/tree/master/Tutorials/oxyplayground-quick-start-for-building-prototypes/Screenshots/4.png)

Отлично! Теперь мы видим картинку, которая расположена в координатах 50 50 относительно левого верхнего угла окна. Теперь давайте разберем код:

```python
from OxyEngine import *
``` 
Загружаем все необходимые модули из OxyEngine. Эта строка необходима в любом Python файле, где вы используете функционал движка.

```python
content = {}
``` 
Просто для удобства: используем словарь для хранения ресурсов, который в последствие наполняем.

```python
def onLoad(sender, args):
    content['image'] = Oxy.Resources.LoadTexture('Content/image')
```
Весь движок OxyEngine построен на принципе событий. Происходит событие -> вызываются слушатели. Подробнее об паттерне Publisher-Subscriber можно почитать **[тут](https://en.wikipedia.org/wiki/Publish%E2%80%93subscribe_pattern)**. 

В данном примере мы создаем функцию onLoad, которую в дальнейшем привяжем к событию "load", которое происходит когда игра загружается. Тут мы загружаем нашу картинку используя API OxyEngine. `Oxy.Resources.LoadTexture` принимает в качестве аргумента строку, которая описывает путь к файлу с текстурой (в нашем случае `image.xnb`). **Расширение указывать не нужно**. sender - это обьект, который начал событие, а args - это обьект, содержащий аргументы. В данном примере мы их игнорируем, так как они не несут ничего полезного.

```python
def onDraw(sender, args):
    Oxy.Graphics.Draw(content['image'], 50, 50)
```
Тут мы создаем другой слушатель событий, на этот раз события "draw". Оно отвечает за любую отрисовку на экран, тут необходимо помещать код рисования, что мы и сделали. Первый параметр `Oxy.Graphics.Draw` отвечает за текстуру, которую мы рисуем, второй и третий - за позицию на экране.

```python
Oxy.Events.Global.StartListening("load", onLoad)
Oxy.Events.Global.StartListening("draw", onDraw)
```
Ключевой момент - тут происходит связывание слушателей с событиями. "load" -> onLoad, "draw" -> onDraw.

### Добавим интерактивности

Сейчас мы просто видим картинку, которая ничего не делает. Давайте добавим возможность перемещения по экрану. Для этого изменим наш код следующим образом:

```python
from OxyEngine import *

content = {}
properties = {}


def onLoad(sender, args):
    content['image'] = Oxy.Resources.LoadTexture('Content/image')
    properties['x'] = 50
    properties['y'] = 50
    properties['speed'] = 150 # pixels per second


def onUpdate(sender, args):
    if Oxy.Input.IsKeyPressed('right'):
        properties['x'] += properties['speed'] * args.DeltaTime
    if Oxy.Input.IsKeyPressed('left'):
        properties['x'] -= properties['speed'] * args.DeltaTime
    if Oxy.Input.IsKeyPressed('down'):
        properties['y'] += properties['speed'] * args.DeltaTime
    if Oxy.Input.IsKeyPressed('up'):
        properties['y'] -= properties['speed'] * args.DeltaTime


def onDraw(sender, args):
    Oxy.Graphics.Draw(content['image'], properties['x'], properties['y'])


Oxy.Events.Global.StartListening("load", onLoad)
Oxy.Events.Global.StartListening("update", onUpdate)
Oxy.Events.Global.StartListening("draw", onDraw)
```

Разберем новый код:
```python
properties = {}
```
Тут мы будем хранить разного рода переменные, которые нам нужны.

```python
properties['x'] = 50
properties['y'] = 50
properties['speed'] = 150 # pixels per second
```
Установим координаты картинки и скорость.

```python
def onUpdate(sender, args):
    if Oxy.Input.IsKeyPressed('right'):
        properties['x'] += properties['speed'] * args.DeltaTime
    if Oxy.Input.IsKeyPressed('left'):
        properties['x'] -= properties['speed'] * args.DeltaTime
    if Oxy.Input.IsKeyPressed('down'):
        properties['y'] += properties['speed'] * args.DeltaTime
    if Oxy.Input.IsKeyPressed('up'):
        properties['y'] -= properties['speed'] * args.DeltaTime
```
Новый слушатель событий. Событие "update" вызывается перед "draw", служит для основной игровой логики. В нашем случае мы с помощью `Oxy.Input.IsKeyPressed` проверяем нажата ли определенная кнопка клавиатуры (в данном случае стрелки up, right, down, left). Мы специально умножаем на `args.DeltaTime`, это число секунд, которое прошло с прошлого вызова "update". Умножив мы сделаем так, что speed пикселей будет пройдено ровно за 1 секунду (s = v * t из физики). Это также даст полезный эффект, при котором у людей с разным FPS скорость движения будет расчитываться исходя из этого же FPS.

```python
Oxy.Events.Global.StartListening("update", onUpdate)
```
Ну и наконец добавим слушатель "update" событий.

---

Многим этот урок покажется излишне сложным, ведь мы производили начальную настройку всего проекта. В будущем вместе с OxyPlayground будет поставлятся специальная утилита для генерации проектов, а пока мы будем основываться в дальнейших статьях именно на это шаблоне. Исходный код урока вы можете найти **[тут](https://github.com/OxyTeam/WIki/tree/master/Tutorials/oxyplayground-quick-start-for-building-prototypes/Sources)**.


Успехов!