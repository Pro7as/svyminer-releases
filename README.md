# svyminer

GPU miner for **Solvyren (SVY)**, NVIDIA, Linux x86_64. Dev fee: **3 %**.

## Download

[Latest release](https://github.com/Pro7as/svyminer-releases/releases/latest): `svyminer`, `smw_engine`, `vectors.txt`, `SHA256SUMS`.
Put the files in one folder and check them with `sha256sum -c SHA256SUMS`. Windows — run under WSL2.

## Connect

```
chmod +x svyminer smw_engine
./svyminer --pool svy.begemod.xyz:3480 --user YOUR_SVY_ADDRESS.rig1
```

```
--pool host:port         pool address
--user ADDRESS.rig_name  your SVY address + worker name
--device N               GPU index (default 0)
```

Pool and stats: <https://svy.begemod.xyz>

---

# svyminer (RU)

Майнер Solvyren (SVY) для видеокарт NVIDIA, Linux x86_64. Комиссия: **3 %**.

## Скачать

[Последний выпуск](https://github.com/Pro7as/svyminer-releases/releases/latest): `svyminer`, `smw_engine`, `vectors.txt`, `SHA256SUMS`.
Положите файлы в одну папку и проверьте: `sha256sum -c SHA256SUMS`. Windows — через WSL2.

## Подключение

```
chmod +x svyminer smw_engine
./svyminer --pool svy.begemod.xyz:3480 --user ВАШ_АДРЕС_SVY.rig1
```

```
--pool host:port         адрес пула
--user АДРЕС.имя_рига    ваш адрес SVY + имя воркера
--device N               номер видеокарты (по умолчанию 0)
```

Пул и статистика: <https://svy.begemod.xyz>
