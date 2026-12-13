# ДЗ №4. Облака

ФИО: Чичерин Тимофей Алексеевич  
Ожидаемые баллы: 10  
Бонусы за Terraform: 0

Всё выполнено 13 декабря 2026 в каталоге `default`. Снимки и видео — в [media/](media/).

## 4 балла. Вход в консоль

![Консоль Yandex Cloud](media/01-console-login.png)

## 6 баллов. Сеть, подсеть и ВМ

Сеть `hw4-network`, подсеть `hw4-subnet-a` (`10.42.1.0/24`, `ru-central1-a`). ВМ `hw4-vm-1` — Ubuntu 26.04, 2 vCPU, 2 ГиБ, 20 ГиБ, внутренний адрес `10.42.1.8`, публичный `89.169.152.232`.

![Сеть и подсеть](media/02-network-subnet.png)

![ВМ hw4-vm-1](media/03-vm1-overview.png)

Подключился по SSH и выполнил команды:

```text
$ hostname
hw4-vm-1
$ ip -brief address
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0             UP             10.42.1.8/24 metric 100 fe80::d20d:14ff:fe6e:d26c/64
```

## 8 баллов. Две ВМ за балансировщиком

Две ВМ без публичных IP: `hw4-backend-b` (`10.42.3.22`) и `hw4-backend-a-demo` (`10.42.3.23`). Обе за внешним балансировщиком `hw4-external-alb` с проверкой `GET /healthz` на порту 8080. Входящий трафик на бэкенды разрешён только из подсети балансировщика.

Схема:

```text
Клиент --HTTP:80--> hw4-external-alb --HTTP:8080--> hw4-backend-b       10.42.3.22
                                   \--HTTP:8080--> hw4-backend-a-demo  10.42.3.23
```

У бэкендов нет публичных IP, входящий 8080 разрешён только из подсети балансировщика `10.42.2.0/27`.

![Бэкенд-ВМ](media/06-backends-vm-list.png)

Проверка:

```text
[{"ip":"10.42.3.22","health":["HEALTHY"]},{"ip":"10.42.3.23","health":["HEALTHY"]}]
      5 Hello from hw4-backend-a-demo
      5 Hello from hw4-backend-b
HW4 PROBE hw4-backend-a-demo -> 10.42.3.22:8080 TimeoutError: timed out
HW4 STOP hw4-backend-a-demo service=inactive
     10 Hello from hw4-backend-b
HW4 LEVEL 8 CHECKS PASSED
```

## 10 баллов. Очередь и группа прерываемых ВМ

Клиент обращается к балансировщику, тот передаёт запрос в Cloud Function, функция кладёт задание в FIFO-очередь `hw4-jobs.fifo`. Задания разбирает группа `hw4-workers` из прерываемых ВМ (от 1 до 3), результаты складываются в Object Storage.

![Обзор группы](media/09-workers-group-overview.png)

![ВМ группы](media/10-workers-group-vms.png)

Отправил 24 задания: очередь выросла до 24 сообщений, группа поднялась с 1 до 3 ВМ и сама вернулась к одной. Сохранились все 24 результата.

![Графики за 20:16–20:36](media/11-workers-monitoring.png)

Во время задания `hw4-scale-interruption` остановил ВМ. Группа подняла её заново, задание доставилось повторно (`receive_count=3`) и выполнилось успешно. Результат сохранён до подтверждения сообщения в очереди.

![Логи группы](media/12-workers-logs-interruption.png)

![Результат задания](media/13b-results-object-content.png)

![Метаданные результата](media/13c-results-object-meta.png)

Видео: [media/hw4-process.mov](media/hw4-process.mov) — обзор группы, вкладка ВМ, графики за 20:16–20:36, логи и результат задания.

Код и конфигурация: [архив уровня 8](archives/hw4-level8-configuration.zip), [архив уровня 10](archives/hw4-level10-configuration.zip).
