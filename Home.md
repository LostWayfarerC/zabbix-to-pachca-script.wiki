## Установка зависимостей ##
sudo apt update && sudo apt install python3 python3-*
## Установка скрипта на сервер ##
1) git clone https://github.com/LostWayfarerC/zabbix-to-pachca-script && cd zabbix-to-pachca-script
2) cp zabbix-to-pachka.py /usr/lib/zabbix/alertscripts/ && /usr/lib/zabbix/alertscripts/
3) sudo chmod +x zabbix-to-pachka.py
4) sudo mkdir /var/lib/zabbix/pachca_cache && sudo touch /var/lib/zabbix/pachca_cache/message_ids.json
5) sudo chown -R zabbix:zabbix /var/lib/zabbix/pachca_cache/
## Настройка метода оповещения в веб интерфейсе сервера Zabbix ##
Оповещения - способы оповещений - создать способ оповещения.
![image](https://github.com/user-attachments/assets/ca15e837-a4ea-4cec-8fe7-83f1fc9b5397)
<ВАШ_ТОКЕН> заменить на сгенерированный токен бота Пачки
Шаблоны выставляем следующие:
![image](https://github.com/user-attachments/assets/9bb687cd-54df-4d6a-aac2-f51b831e800f)
Сохраняем и идем в настройку оповещения либо вас, либо сервисного аккаунта, в котором мы укажем айди нашего канала 
Пользователи - Пользователи - <Ваш-пользователь> - Оповещения - Добавить
![image](https://github.com/user-attachments/assets/11ccc57f-fc70-4d1b-b04f-e0c9b50c5f4e)
<ID_КАНАЛА_В_ПАЧКЕ_С_БОТОМ> - Заменить на айди канала.

