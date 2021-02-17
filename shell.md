#### Запись вывода скрипта в шаблоне с указанием timestamp, message
```bash
$./script.sh | awk -v squot="'" '{ print "{timestamp: "squot strftime("%Y-%m-%d %H:%M:%S")squot", message: "squot $0squot"}"}' >> output.log
$ cat output.log
{timestamp: '2020-12-31 00:00:00', message: 'I want to be a json message!'}
{timestamp: '2020-12-31 00:00:00', message: 'I also want to be a json message!'}
```

#### Проверка выполнения скрипта для отладки
```bash
bash -x scriptname.sh
```

#### Вырезать часть строки с точкой (XYZ.AFGAJ)

```bash
InputVar="ABC SDFSG XYZ.AFGAJK JKK"

$ echo "$InputVar" | cut -d ' ' -f 3
XYZ.AFGAJK
$ echo "$InputVar" | awk '/\./' RS=' '
XYZ.AFGAJK
$ echo "$InputVar" | awk '{for(i=1;i<=NF;i++) if(match($i,"\\.")) print $i}'
XYZ.AFGAJK
$ echo "$InputVar" | sed -n 's/.* \([^ .]*[.][^ .]*\) .*/\1/p'
XYZ.AFGAJK
```

#### Вывести символ "=" в одной строчке 100 раз
 
```bash
$ printf '=%.0s' {1..100}
====================================================================================================
# до конца экрана
$ printf '=%.0s' $(seq 1 $(tput cols))
====================================================================================================
$ for i in {1..100}; do echo -n =; done
====================================================================================================
$ for i in $(seq 100); do echo -n '='; done
====================================================================================================
```