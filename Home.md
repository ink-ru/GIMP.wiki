scale_resize.py - обрезает и меняет размер изображения

> Для установки необходимо сохранить файл скрипта (https://raw.githubusercontent.com/ink-ru/GIMP/master/scale_resize.py) в папку плагинов GIMP. См. инструкцию ниже.

Во время установки GIMP необходимо убедится, что устанавливается поддержка плагинов на языке python (так и происходит по умолчанию)

[[https://github.com/ink-ru/GIMP/blob/master/img/1.jpg|alt=GIMP instalation]]
[[https://github.com/ink-ru/GIMP/blob/master/img/2.jpg|alt=GIMP python support]]

Путь к паке плагинов всегда можно посмотреть в настройках. По умолчанию это - C:\Users\User_name\\.gimp-2.8\plug-ins (где User_name - имя вашего пользователя).

[[https://github.com/ink-ru/GIMP/blob/master/img/3.jpg|alt=GIMP pludins path in Windows]]

Для того чтобы данная директория гарантированно появилась, необходимо хоть раз запустить GIMP.

Перейдите по ссылке - https://raw.githubusercontent.com/ink-ru/GIMP/master/scale_resize.py и (путем нажатия Ctrl+S) сохраните файл скрипта в папку с плагинами вашего пользователя.

[[https://github.com/ink-ru/GIMP/blob/master/img/4.jpg|alt=GIMP pludin saving]]

Перезапустите GIMP. Теперь вы можете вызвать плагин для любого изображения выбрав пункт меню "Фильтры" - "DoItUp" - "Resize & scale".

[[https://github.com/ink-ru/GIMP/blob/master/img/5.jpg|alt=GIMP pludin opening]]

Откроется окно параметров в котором, как правило, ничего менять не нужно. Просто нажимаем "Enter". И после появления подтверждения окончания работы плагина закрываем его повторным нажатием клавиши "Enter".

[[https://github.com/ink-ru/GIMP/blob/master/img/6.jpg|alt=GIMP pludin saving]]

Внимание! Плагин автоматически перезаписывает открытый файл после обрезки. При этом качественные характеристики берутся из настроек по умолчанию. Изменить их можно при ручном сохранении изображения (см. рис. ниже)

[[https://github.com/ink-ru/GIMP/blob/master/img/8.jpg|alt=GIMP saving quality]]

Чтобы сократить время запуска плагина для него можно задать сочетание клавиш в пункте меню - "Правка" - "Комбинации клавиш". В поиске наберите название плагина - "Resize & scale" и установите сочетание клавиш в специальном поле.

[[https://github.com/ink-ru/GIMP/blob/master/img/7.jpg|alt=GIMP pludin shortcut]]

Если вам больше нравится задавать размеры без использования соотношения сторон, используйте скрипт - resize.py
(https://raw.githubusercontent.com/ink-ru/GIMP/master/resize.py)


