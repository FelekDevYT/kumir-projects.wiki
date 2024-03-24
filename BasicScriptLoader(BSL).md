# BSL Script Loader - loader for FelsCraft in this you could create a mod!(This guide for BSL 0.3)
## Регистация item для инвенторя
WARNING!<br>
In 0.3 add random generation of you block,this function is not stable .<br>
Please not use this function!<br>
<br>
вначале надо поместить в конец кода игры скрипты BSL,<br>
затем создать алгоритм MODIFICATION<br>
и в нем писать код использую ТОЛЬКО сфункции BSL ,что бы не сломать игру<br>
вот пример алгоритма MODIFICATION<br>
алг MODIFICATION<br>
нач<br>
   BSL_REGISTER_ITEM(8,"butter","yellow")<br>
кон<br>
в строчке BSL_REGISTER_ITEM(цел ID,лит NAME,лит COLOR)<br>
ID - от 8 до 16(по порядку)<br>
NAME - имя для отображения<br>
COLOR - цвет блока из доступных в соответствующей версии<br>
<br>
Алгоритм BSL_GENERATION_BLOCK(цел ID,цел MAX_Y):<br>
рандомно генерирует блок записанный в качестве Id,<br>
начиная с 0 и заканчивая MAX_Y<br>
<br>
Далее ,после того как вы сделали эти действия в алгоритме Starter<br>
допишите это:<br>
Initialisation<br>
Generation<br>
MODIFICATION |||это и есть ваш алгоритм<br>
цел с<br>