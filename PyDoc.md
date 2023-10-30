# Narzędzie PyDoc

[Link](https://docs.python.org/3/library/pydoc.html)

## Instalacja
To narzędzie jest dostępne jako moduł do instalacji z managera pakietów `pip` przez twórców Python'a
* `pip install pydoc`
* `python3 -m pip install pydoc`

## Użycie 
Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:
* `pydoc -w 4TP`
* `pydoc -w pydoc -w MojModul/4TP`

Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:
* `python3 -m pydoc -w 4TP`
* `python3 -m pydoc -w MojModul/4TP`

## Wynik