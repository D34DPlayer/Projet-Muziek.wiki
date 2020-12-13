Voici une liste de fonctionnalités avancées utilisées dans le projet et où les voir en action, chacune n'est montrée qu'une fois pour faciliter la validation mais elles sont pour la plupart utilisées dans plusieurs fichiers différents.

## [main.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/main.py)

L38: Dict comprehension.

## [libs/cli/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py)

L52, L57...: Ternary operator.

L74, L111...: Context manager use.

L115, L237...: Iterator unpackaging.

L615, L552: List comprehension.

## [libs/cli/cli_test.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/cli_test.py)

Everywhere: assert for testing.

L13: Generator creation.

L17: Generator use.

L9, L23, L64...: Use of the monkeypatch and capsys pytest fixtures.

## [libs/cli/utils.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py)

L21, L44: max with generator.

L42: Dict comprehension with enumerate.

L42: Dict unpacking.

L97: Use of set to remove duplicates.

L138: Regex.

L164: List comprehension with enumerate.

L206: "Tuple" comprehension.

## [libs/db/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py)

L49: Decorator creation.

L54, L58...: Exception handling.

L81, L91: Context manager creation + operator overload.

L134, L164...: Decorator use.

L271, L314...: map on an Iterator.

L485: List slices.

## [libs/download/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/downloader/__init__.py)

L20: Class inheritance.

## [libs/youtube_api/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/__init__.py)

Every request: context manager.

L28, L104, ...: List comprehension.

L34: Regex.

L104, 126, ...: Dict unpacking.

## [libs/youtube_api/oauth2.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/oauth2.py)

L28: Custom Exception

L32, L89: Class inheritance.