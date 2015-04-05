Вьюер (он же --- монитор, визуализатор) работает в браузере.

Для запуска необходимо выполнить следующие шаги:

#. В одном терминале запустить имитацию сервера игры. Имитация сервера
   позволяет присоединяться вьюерам и отдает им случайно меняющееся игровое поле.
   Когда будет реальный игровой сервер, этот шаг будет ненужным.
   Для запуска:

   .. sourcecode:: sh

       $ cd angry-balls/personal/dmitryvk-ui/random-server
       $ make
       $ ./random-server --port 9011
       Listening on port 9011
   Аргументы командной строки для :code:`random-server`:

   #. :code:`--help` Выводит справку
   #. :code:`--port XYZ` Указывает, на каком порту запустить сервер
#. В другом терминале:

   .. sourcecode:: sh

       $ cd angry-balls/personal/dmitryvk-ui/web-ui-client
       $ make
       $ ./ui-webserver --http-port 9010 --game-server-host localhost --game-server-port 9011
       Listening on port 9010
       Connected to game server as viewer with id = 0
   Аргументы командной строки для :code:`ui-webserver`:

   #. :code:`--help` Выводит справку
   #. :code:`--http-port XYZ` Указывает, на каком порту запустить веб-сервер
   #. :code:`--game-server-host host` Указывает имя хоста, на котором расположен игровой сервер
   #. :code:`--game-server-port port` Указывает порт, на котором расположен игровой сервер
#. В браузере открыть http://localhost:9010/
#. Нажать кнопку "▶". Красные кружки должны немного двигаться.

.. image:: https://bitbucket.org/repo/pMr6zp/images/3856760531-screenshot.png
   :alt: screenshot.png

(Кнопка "▶" начинает периодический опрос вьюера о состоянии игрового поля, "■" прекращает опрос вьюера).

Большой зеленый круг - игровое поле

Красные круги - игроки

Желтые круги - монеты