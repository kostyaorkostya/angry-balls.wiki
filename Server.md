Как собрать проект

* В директории src/server выполнить

    scons

* В директории src/client выполнить

    scons

Пример того, как запускать:

* В директории src/server

    ./release/game_server  --min-players-count 1 --max-players-count 10 --max-states-count 700 --time-delta 100 --max-velocity 5.0 --coin-probability 0.007 --player-radius 1.0 --field-radius 100.0 --coin-radius 0.7 --port 8992


* После этого в директории src/client

    ./release/gamer --port 8992 --strategy move-to-closest


Игра начнется. Далее можно подключать других игроков.