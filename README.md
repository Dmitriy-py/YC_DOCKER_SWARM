# Домашнее задание к занятию 6. «Оркестрация кластером Docker контейнеров на примере Docker Swarm»

## ` Дмитрий Климов `

## Задача 1

Создайте ваш первый Docker Swarm-кластер в Яндекс Облаке. Документация swarm: https://docs.docker.com/engine/reference/commandline/swarm_init/

Создайте 3 облачные виртуальные машины в одной сети.

Установите docker на каждую ВМ.

Создайте swarm-кластер из 1 мастера и 2-х рабочих нод.

Проверьте список нод командой:
```
docker node ls

```

## Ответ:

Вывод команды ` docker node ls `

```terraform
ID                            HOSTNAME               STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
mh5ga665prapejobtf57zcwnu *   fhm21v35igbske3p09a6   Ready     Active         Leader           24.0.2
vkdhmc2nka3zjpjai20yiuiyq     fhm61ga4tdvn1r05ip21   Ready     Active                          24.0.2
3usixmsagray6cx91ee5o5tdg     fhmf00b7mgju8dgm6auj   Ready     Active                          24.0.2
```

<img width="1920" height="1080" alt="Снимок экрана (1686)" src="https://github.com/user-attachments/assets/f834b861-8555-4767-b348-63b921c5ccca" />



