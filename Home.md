Добро пожаловать в вики TabletOS!

Требования приложений к системе:

* Используйте пространство монитора 1;2;screenWidth;screenHeight-1
* Используйте TabletOSGraphics.drawBars() перед/после отрисовки интерфейса программы
* Получаете событие `touch(_;x=1;y=screenHeight;_;_)` - вызывайте TabletOSGraphics.drawMenu(). Прочитайте [документацию](https://github.com/HeroBrine1st/TabletOS/wiki/TabletOSGraphics#drawmenustring-or-boolean) для информации о том, что нужно делать с возвращаемым значением.
* При получении события `touch(_;_;y=1;_;_)` - вызывайте [TabletOSGraphics.processStatusBar(x,y)](https://github.com/HeroBrine1st/TabletOS/wiki/TabletOSGraphics#processstatusbarxy)
* Следуйте языку системы - он хранится в TabletOSCore.settings.language
* Если вы получаете событие `touch(_;x~=1;y=screenHeight;_,_)`, получить, что хочет пользователь можно через [TabletOSGraphics.clickedToBarButton(touchX,touchY)](https://github.com/HeroBrine1st/TabletOS/wiki/TabletOSGraphics#clickedtobarbuttontouchxtouchystring-or-nil)