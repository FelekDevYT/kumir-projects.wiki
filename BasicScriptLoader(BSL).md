# BSL Script Loader - loader for FelsCraft in this you could create a mod!(This guide for BSL 0.5)
## Регистация item для инвенторя
вначале надо поместить в конец кода игры скрипты BSL,<br>
затем создать алгоритм MODIFICATION<br>
и в нем писать код использую ТОЛЬКО сфункции BSL ,что бы не сломать игру<br>
вот пример алгоритма MODIFICATION<br>
алг MODIFICATION<br>
нач<br>
   BSL_REGISTER_BLOCK(8,"butter","yellow")<br>
кон<br>
в строчке BSL_REGISTER_BLOCK(цел ID,лит NAME,лит COLOR)<br>
ID - от 8 до 16(по порядку)<br>
NAME - имя для отображения<br>
COLOR - цвет блока из доступных в соответствующей версии<br>
<br>
## Алгоритм BSL_GENERATION_BLOCK(цел ID,цел MAX_Y,цел рандом1,цел рандом2):<br>
рандомно(рандом1 и рандом2 числа генератора(для изменения шанса - изменяйте их))<br>
генерирует блок записанный в качестве Id,<br>
начиная с 0 и заканчивая MAX_Y<br>
<br>
## Алгоритм BSL_GENERATION_BIOME(цел ID,цел ID2,цел BiomeType)<br>
рандомно генерирует биом как в Alpha 0.3.4<br>
ID - подземный блок(в classic - камень)<br>
ID2 - наземный блок(в classic - трава)<br>
BiomeType - тип биома<br>
Возможные типы:<br>
1 - plains type(как в оригинале биом pldins)<br>
<br>
## Регистрация твоего мода<br>
Далее ,после того как вы сделали эти действия в алгоритме Starter<br>
допишите это:<br>
Initialisation<br>
Generation<br>
MODIFICATION |||это и есть ваш алгоритм<br>
цел с<br>