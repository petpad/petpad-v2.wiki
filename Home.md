# Развёртывание

## Используемое ПО

* Nginx
* PHP 7 (FPM)
  * CURL
  * JSON
  * PgSQL
  * OpCache
  * APCu
* PostgreSQL 9.6

## Настройка php

### Настройка APCu

    extension=apcu.so
    apc.enabled=1
    apc.enable_cli=1
