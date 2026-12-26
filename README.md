# py38deps

As older versions of Python gradually end of like, many Python dependencies have raised their minimum python version requirements. `py38deps` backports their latest versions to older Python versions, aiming to support at least Python 3.8.

## Usage

The backported wheels are published to a [pip index](https://py38deps.github.io/py38deps/simple/) built from this repository's tags and GitHub releases:

```bash
pip install --extra-index-url https://py38deps.github.io/py38deps/simple/ <package>
```

Keep PyPI as the primary index - packages that are not backported here, and their dependencies, still come from PyPI. To set it once and for all:

```bash
pip config set global.extra-index-url https://py38deps.github.io/py38deps/simple/
```

With `uv` (put your own index, if any, in the `--index-url` slot):

```bash
uv pip install --index-url https://pypi.org/simple/ \
               --extra-index-url https://py38deps.github.io/py38deps/simple/ \
               --index-strategy unsafe-best-match <package>
```

`--index-strategy unsafe-best-match` is what makes uv behave like pip: it merges
the candidates of both indexes. With uv's default `first-index` strategy the
candidates for a package are limited to the first index that lists it, so a
version that only PyPI has (for example `msgspec==0.18.6` on cp38) fails with
"No solution found". The "unsafe" in the name is about dependency confusion in
general; here the extra index is this repository's own, so merging the two
indexes is the point.

There is also a [flat page](https://py38deps.github.io/py38deps/flat/) listing every wheel, for use with `--find-links`:

```bash
pip install --no-index --find-links https://py38deps.github.io/py38deps/flat/ <package>
```

Every link points straight at the wheel in its GitHub release and carries the recorded sha256. The index is rebuilt by CI from the repository's tags and release pages (`pypisite/`), so a new backport becomes installable as soon as its release is published.

## Maintained dependencies

| Dep Name          | Official Repo                                                | Our Repo                                                     | Latest Version | Backport Low To | LIMITS |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------- |-----------------| ------ |
| msgspec           | [msgspec/msgspec](https://github.com/msgspec/msgspec)        | [py38deps/msgspec](https://github.com/py38deps/msgspec)      | 0.23.0         | cp38~cp315t     | [LIMITS](doc/LIMITS-msgspec.md) |
| zstandard         | [indygreg/python-zstandard](https://github.com/indygreg/python-zstandard) | [py38deps/python-zstandard](https://github.com/py38deps/python-zstandard) | 0.26.0         | cp38~cp315      |        |
| hyperframe        | [python-hyper/hyperframe](https://github.com/python-hyper/hyperframe) | [py38deps/hyperframe](https://github.com/py38deps/hyperframe) | 6.2.1          | cp38+           |        |
| hpack             | [python-hyper/hpack](https://github.com/python-hyper/hpack) | [py38deps/hpack](https://github.com/py38deps/hpack) | 4.2.0          | cp38+           |        |
| h2                | [python-hyper/h2](https://github.com/python-hyper/h2) | [py38deps/h2](https://github.com/py38deps/h2) | 4.4.1          | cp38+           |        |
| wsproto           | [python-hyper/wsproto](https://github.com/python-hyper/wsproto) | [py38deps/wsproto](https://github.com/py38deps/wsproto) | 1.3.2          | cp38+           |        |
| cffi              | [python-cffi/cffi](https://github.com/python-cffi/cffi) | [py38deps/cffi](https://github.com/py38deps/cffi) | 2.1.1          | cp38~cp315t     |        |
| attrs             | [python-attrs/attrs](https://github.com/python-attrs/attrs) | [py38deps/attrs](https://github.com/py38deps/attrs) | 26.1.0         | cp38+           |        |
| idna              | [kjd/idna](https://github.com/kjd/idna) | [py38deps/idna](https://github.com/py38deps/idna) | 3.22           | cp38+           |        |
| trio              | [python-trio/trio](https://github.com/python-trio/trio) | [py38deps/trio](https://github.com/py38deps/trio) | 0.35.0         | cp38+           |        |
| PyAV              | [PyAV-Org/PyAV](https://github.com/PyAV-Org/PyAV) | [py38deps/PyAV](https://github.com/py38deps/PyAV) | 18.1.0         | cp38~cp314t     |        |
| hypercorn         | [pgjones/hypercorn](https://github.com/pgjones/hypercorn) | [py38deps/hypercorn](https://github.com/py38deps/hypercorn) | 0.18.0         | cp38+           |        |
| anyio             | [agronholm/anyio](https://github.com/agronholm/anyio) | [py38deps/anyio](https://github.com/py38deps/anyio) | 4.16.0         | cp38+           | [LIMITS](doc/LIMITS-anyio.md) |
| python-multipart  | [Kludex/python-multipart](https://github.com/Kludex/python-multipart) | [py38deps/python-multipart](https://github.com/py38deps/python-multipart) | 0.0.37         | cp38+           |        |
| truststore        | [sethmlarson/truststore](https://github.com/sethmlarson/truststore) | [py38deps/truststore](https://github.com/py38deps/truststore) | 0.10.5         | cp38+           | [LIMITS](doc/LIMITS-truststore.md) |
| PyJWT             | [jpadilla/pyjwt](https://github.com/jpadilla/pyjwt) | [py38deps/pyjwt](https://github.com/py38deps/pyjwt) | 2.15.1         | cp38+           |        |
| httpx2            | [pydantic/httpx2](https://github.com/pydantic/httpx2) | [py38deps/httpx2](https://github.com/py38deps/httpx2) | 2.18.1         | cp38+           | [LIMITS](doc/LIMITS-httpx2.md) |
| httpcore2         | [pydantic/httpx2](https://github.com/pydantic/httpx2) | [py38deps/httpx2](https://github.com/py38deps/httpx2) | 2.18.1         | cp38+           | [LIMITS](doc/LIMITS-httpx2.md) |
| markdown-it-py    | [executablebooks/markdown-it-py](https://github.com/executablebooks/markdown-it-py) | [py38deps/markdown-it-py](https://github.com/py38deps/markdown-it-py) | 4.4.0          | cp38+           |        |
| Pygments          | [pygments/pygments](https://github.com/pygments/pygments) | [py38deps/pygments](https://github.com/py38deps/pygments) | 2.21.0         | cp38+           |        |
| rich              | [Textualize/rich](https://github.com/Textualize/rich) | [py38deps/rich](https://github.com/py38deps/rich) | 15.0.0         | cp38+           |        |
| MarkupSafe        | [pallets/markupsafe](https://github.com/pallets/markupsafe) | [py38deps/markupsafe](https://github.com/py38deps/markupsafe) | 3.0.4          | cp38~cp315t     |        |
| typing_extensions | [python/typing_extensions](https://github.com/python/typing_extensions) | [py38deps/typing_extensions](https://github.com/py38deps/typing_extensions) | 4.16.0         | cp38+           | [LIMITS](doc/LIMITS-typing_extensions.md) |
| starlette         | [Kludex/starlette](https://github.com/Kludex/starlette) | [py38deps/starlette](https://github.com/py38deps/starlette) | 1.11.2         | cp38+           | [LIMITS](doc/LIMITS-starlette.md) |
| watchfiles        | [samuelcolvin/watchfiles](https://github.com/samuelcolvin/watchfiles) | [py38deps/watchfiles](https://github.com/py38deps/watchfiles) | 1.3.0          | cp38~cp314t     |        |
| PyYAML            | [yaml/pyyaml](https://github.com/yaml/pyyaml) | [py38deps/pyyaml](https://github.com/py38deps/pyyaml) | 6.0.5          | cp38~cp314t     |        |
| propcache         | [aio-libs/propcache](https://github.com/aio-libs/propcache) | [py38deps/propcache](https://github.com/py38deps/propcache) | 0.5.4          | cp38~cp315t     |        |
| multidict         | [aio-libs/multidict](https://github.com/aio-libs/multidict) | [py38deps/multidict](https://github.com/py38deps/multidict) | 7.3.0          | cp38~cp315t     | [LIMITS](doc/LIMITS-multidict.md) |
| yarl              | [aio-libs/yarl](https://github.com/aio-libs/yarl) | [py38deps/yarl](https://github.com/py38deps/yarl) | 1.25.1         | cp38~cp315t     |        |
| apkutils2         | [codeskyblue/apkutils2](https://github.com/codeskyblue/apkutils2) | [py38deps/apkutils2](https://github.com/py38deps/apkutils2) | 1.0.0          | cp38+           |        |

## Upstream tracking

Every row above is compared with the newest stable tag of its official repository once a day
(`.github/workflows/upstream-tracker.yml`, also re-run when a release or a tag is published).
A dependency that is behind gets a single issue labelled `backport`: it is rewritten when upstream
moves on, and closed automatically as soon as a release here covers the newest upstream version.
The same comparison runs locally with:

```bash
python -m devtool.track_backports --dry-run
```
