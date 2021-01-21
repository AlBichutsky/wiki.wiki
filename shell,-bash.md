### Запись вывода скрипта в шаблоне с указанием timestamp, message
```bash
./script.sh | awk -v squot="'" '{ print "{timestamp: "squot strftime("%Y-%m-%d %H:%M:%S")squot", message: "squot $0squot"}"}' >> output.log
```