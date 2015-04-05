Для сборки [JsonCpp](http://jsoncpp.sourceforge.net/) потребуется установить [scons](http://www.scons.org/):

- `apt-get install scons` под Linux
- `brew install scons` под Mac OS

Вопрос на стековерфлоу про то, как собрать JsonCpp под линукс [link](http://stackoverflow.com/questions/4628922/building-jsoncpp-linux-an-instruction-for-us-mere-mortals).

Вкратце это делается так для Linux и Mac OS X:

`$ cd \path\to\jsoncpp\`

`$ scons platform=linux-gcc`