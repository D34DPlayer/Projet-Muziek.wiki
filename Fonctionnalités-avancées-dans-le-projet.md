Voici une liste de fonctionnalités avancées utilisées dans le projet et où les voir en action, chacune n'est montrée qu'une fois pour faciliter la validation mais elles sont pour la plupart utilisées dans plusieurs fichiers différents.


## [main.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/main.py)

[L39](https://github.com/D34DPlayer/Projet-Muziek/blob/master/main.py#L39): Dict comprehension.


## [libs/cli/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py)

[L52](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L52), [L57](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L57)...: Ternary operator.

[L74](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L74), [L111](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L111)...: Context manager use.

[L115](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L115), [L237](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L237)...: Iterator unpackaging.

[L615](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L615), [L552](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/__init__.py#L552): List comprehension.


## [libs/cli/cli_test.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/cli_test.py)

Everywhere: assert for testing.

[L13](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/cli_test.py#L13): Generator creation.

[L17](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/cli_test.py#L17): Generator use.

[L9](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/cli_test.py#L9), [L23](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/cli_test.py#L23), [L64](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/cli_test.py#L64)...: Use of the monkeypatch and capsys pytest fixtures.


## [libs/cli/utils.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py)

[L21](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L21), [L44](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L44): max with generator.

[L42](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L42): Dict comprehension with enumerate.

[L42](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L42): Dict unpacking.

[L97](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L97): Use of set to remove duplicates.

[L138](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L138): Regex.

[L164](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L164): List comprehension with enumerate.

[L206](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/console_interface/utils.py#L206): "Tuple" comprehension.


## [libs/db/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py)

[L49](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L49): Decorator creation.

[L54](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L54), [L58](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L58)...: Exception handling.

[L81](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L81), [L91](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L91): Context manager creation + operator overload.

[L134](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L134), [L164](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L164)...: Decorator use.

[L271](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L271), [L314](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L314)...: map on an Iterator.

[L485](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/database/__init__.py#L485): List slices.


## [libs/download/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/downloader/__init__.py)

[L20](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/downloader/__init__.py#L20): Class inheritance.


## [libs/youtube_api/init.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/__init__.py)

Every request: context manager.

[L28](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/__init__.py#L28), [L104](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/__init__.py#L104), ...: List comprehension.

[L34](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/__init__.py#L34): Regex.

[L104](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/__init__.py#L104), 126, ...: Dict unpacking.


## [libs/youtube_api/oauth2.py](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/oauth2.py)

[L28](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/oauth2.py#L28): Custom Exception

[L32](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/oauth2.py#L32), [L89](https://github.com/D34DPlayer/Projet-Muziek/blob/master/libs/youtube_api/oauth2.py#L89): Class inheritance.