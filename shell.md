### Запись вывода скрипта в шаблоне с указанием timestamp, message
```bash
$./script.sh | awk -v squot="'" '{ print "{timestamp: "squot strftime("%Y-%m-%d %H:%M:%S")squot", message: "squot $0squot"}"}' >> output.log
$ cat output.log
{timestamp: '2020-12-31 00:00:00', message: 'I want to be a json message!'}
{timestamp: '2020-12-31 00:00:00', message: 'I also want to be a json message!'}
```

### Проверка выполнения скрипта для отладки
```bash
bash -x scriptname.sh
```