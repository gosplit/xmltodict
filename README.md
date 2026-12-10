# xmltodict

`xmltodict` is a Python module that makes working with XML feel like you are working with [JSON](http://docs.python.org/library/json.html), as in this ["spec"](http://www.xml.com/pub/a/2006/05/31/converting-between-xml-and-json.html):

[![Build Status](https://app.travis-ci.com/martinblech/xmltodict.svg?branch=master)](https://app.travis-ci.com/martinblech/xmltodict)

```python
>>> print(json.dumps(xmltodict.parse("""
...  <mydocument has="an attribute">
...    <and>
...      <many>elements</many>
...      <many>more elements</many>
...    </and>
...    <plus a="complex">
...      element as well
...    </plus>
...  </mydocument>
...  """), indent=4))
{
    "mydocument": {
        "@has": "an attribute", 
        "and": {
            "many": [
                "elements", 
                "more elements"
            ]
        }, 
        "plus": {
            "@a": "complex", 
            "#text": "element as well"
        }
    }
}
```

## About this fork: `xmltodict-pvmod`

This is a fork of [martinblech/xmltodict](https://github.com/martinblech/xmltodict) 0.13.0, published as
`xmltodict-pvmod` on the JDS-PV `pv-automation-lib` feed. It is a drop-in replacement: it is still imported as
`import xmltodict`, and the default behavior matches upstream 0.13.0 except for the changes listed below.

### Why

The PV automation deploy tool (`Tools/jenkins_deploy.py` in JDS-PV/Automation) reads a Jenkins job's
`config.xml`, changes it, and writes it back. In Jenkins, the order of the elements under `<parameterDefinitions>`
is the order of the fields on the "Build with Parameters" page. Stock xmltodict groups same-named siblings under one
key. That loses their order relative to other siblings, so one round trip reorders the job's parameters:

```python
>>> xmltodict.parse('<p><A>1</A><B>2</B><A>3</A></p>')
{'p': {'A': ['1', '3'], 'B': '2'}}
>>> xmltodict.unparse(_, full_document=False)
'<p><A>1</A><A>3</A><B>2</B></p>'     # B moved after the second A
```

`force_list` does not help. It only decides whether a single child becomes a list, and siblings are still grouped by
name. A `postprocessor` can't help either, because the order is already gone after parsing.

Upstream treats sibling order as a known limitation: see
[#182](https://github.com/martinblech/xmltodict/issues/182), [#125](https://github.com/martinblech/xmltodict/issues/125),
[#142](https://github.com/martinblech/xmltodict/pull/142) and [#340](https://github.com/martinblech/xmltodict/issues/340).
This fork's feature was proposed in [#350](https://github.com/martinblech/xmltodict/pull/350), which was declined. So
it is maintained here.

### What is different from upstream 0.13.0

- **`parse(..., force_seperate_dict=...)`**: keeps document order for the listed elements. The parent's children
  become a list of single-key dicts, in the order they appear in the document. `force_seperate_dict` accepts the
  same forms as `force_list`: `True`, a tuple of tag names, or a callable `(path, key, value)`.

  ```python
  >>> xmltodict.parse('<p><A>1</A><B>2</B><A>3</A></p>', force_seperate_dict=('A',))
  {'p': [{'A': '1'}, {'B': '2'}, {'A': '3'}]}
  ```

- **`unparse()` of a list of single-key dicts**: writes them under one parent element, in list order, so the result
  above round-trips unchanged: `<p><A>1</A><B>2</B><A>3</A></p>`. Upstream writes one `<p>` per list item instead.
- **`force_list`** does not wrap a value that is already a list a second time.
- **Text whitespace is preserved** when parsing (`'  v  '` stays `'  v  '`). This fork's base includes upstream's
  "Ensure significant whitespace is not trimmed" change. Upstream reverted that change in 0.14.2, but this fork keeps
  it on purpose because the deploy tool compares job descriptions before and after editing them.

### Fixes backported from later upstream releases (0.13.0.3)

- `unparse()` rejects unsafe element and attribute names (`<` `>` `/` quotes `=` whitespace, or a leading `?` or `!`)
  with `ValueError`. From upstream 0.15.0/0.15.1 (CVE-2025-9375).
- `unparse()` writes a `None` attribute value as `""` instead of `"None"`. From upstream 1.0.3.
- `unparse()` writes nothing for an empty list. From upstream 1.0.0. This also fixes a regression in this fork: the
  single-parent change used to emit one empty element for `[]`. For example, clearing a Jenkins ListView with
  `jobNames.string = []` produced `<string></string>`.

Other upstream 1.x changes (`force_cdata`, comment round-trip, namespace and text validation, Python 3.11+ only) are
not included. This fork's two features both live in `_emit()` and `push_data()`, which upstream rewrote, so they are
not a simple rebase.

### Versioning and install

Versions are `<upstream base>.<fork patch>`, for example `0.13.0.3`. See [CHANGELOG.md](CHANGELOG.md).

```sh
pip install xmltodict-pvmod \
  --extra-index-url https://pkgs.dev.azure.com/jblprd/JDS-PV/_packaging/pv-automation-lib/pypi/simple/
```

Do not install stock `xmltodict` next to it. Both install the same `xmltodict` module.

## Namespace support

By default, `xmltodict` does no XML namespace processing (it just treats namespace declarations as regular node attributes), but passing `process_namespaces=True` will make it expand namespaces for you:

```python
>>> xml = """
... <root xmlns="http://defaultns.com/"
...       xmlns:a="http://a.com/"
...       xmlns:b="http://b.com/">
...   <x>1</x>
...   <a:y>2</a:y>
...   <b:z>3</b:z>
... </root>
... """
>>> xmltodict.parse(xml, process_namespaces=True) == {
...     'http://defaultns.com/:root': {
...         'http://defaultns.com/:x': '1',
...         'http://a.com/:y': '2',
...         'http://b.com/:z': '3',
...     }
... }
True
```

It also lets you collapse certain namespaces to shorthand prefixes, or skip them altogether:

```python
>>> namespaces = {
...     'http://defaultns.com/': None, # skip this namespace
...     'http://a.com/': 'ns_a', # collapse "http://a.com/" -> "ns_a"
... }
>>> xmltodict.parse(xml, process_namespaces=True, namespaces=namespaces) == {
...     'root': {
...         'x': '1',
...         'ns_a:y': '2',
...         'http://b.com/:z': '3',
...     },
... }
True
```

## Streaming mode

`xmltodict` is very fast ([Expat](http://docs.python.org/library/pyexpat.html)-based) and has a streaming mode with a small memory footprint, suitable for big XML dumps like [Discogs](http://discogs.com/data/) or [Wikipedia](http://dumps.wikimedia.org/):

```python
>>> def handle_artist(_, artist):
...     print(artist['name'])
...     return True
>>> 
>>> xmltodict.parse(GzipFile('discogs_artists.xml.gz'),
...     item_depth=2, item_callback=handle_artist)
A Perfect Circle
Fantômas
King Crimson
Chris Potter
...
```

It can also be used from the command line to pipe objects to a script like this:

```python
import sys, marshal
while True:
    _, article = marshal.load(sys.stdin)
    print(article['title'])
```

```sh
$ bunzip2 enwiki-pages-articles.xml.bz2 | xmltodict.py 2 | myscript.py
AccessibleComputing
Anarchism
AfghanistanHistory
AfghanistanGeography
AfghanistanPeople
AfghanistanCommunications
Autism
...
```

Or just cache the dicts so you don't have to parse that big XML file again. You do this only once:

```sh
$ bunzip2 enwiki-pages-articles.xml.bz2 | xmltodict.py 2 | gzip > enwiki.dicts.gz
```

And you reuse the dicts with every script that needs them:

```sh
$ gunzip enwiki.dicts.gz | script1.py
$ gunzip enwiki.dicts.gz | script2.py
...
```

## Roundtripping

You can also convert in the other direction, using the `unparse()` method:

```python
>>> mydict = {
...     'response': {
...             'status': 'good',
...             'last_updated': '2014-02-16T23:10:12Z',
...     }
... }
>>> print(unparse(mydict, pretty=True))
<?xml version="1.0" encoding="utf-8"?>
<response>
	<status>good</status>
	<last_updated>2014-02-16T23:10:12Z</last_updated>
</response>
```

Text values for nodes can be specified with the `cdata_key` key in the python dict, while node properties can be specified with the `attr_prefix` prefixed to the key name in the python dict. The default value for `attr_prefix` is `@` and the default value for `cdata_key` is `#text`.

```python
>>> import xmltodict
>>> 
>>> mydict = {
...     'text': {
...         '@color':'red',
...         '@stroke':'2',
...         '#text':'This is a test'
...     }
... }
>>> print(xmltodict.unparse(mydict, pretty=True))
<?xml version="1.0" encoding="utf-8"?>
<text stroke="2" color="red">This is a test</text>
```

Lists that are specified under a key in a dictionary use the key as a tag for each item. But if a list does have a parent key, for example if a list exists inside another list, it does not have a tag to use and the items are converted to a string as shown in the example below.  To give tags to nested lists, use the `expand_iter` keyword argument to provide a tag as demonstrated below. Note that using `expand_iter` will break roundtripping.

```python
>>> mydict = {
...     "line": {
...         "points": [
...             [1, 5],
...             [2, 6],
...         ]
...     }
... }
>>> print(xmltodict.unparse(mydict, pretty=True))
<?xml version="1.0" encoding="utf-8"?>
<line>
        <points>[1, 5]</points>
        <points>[2, 6]</points>
</line>
>>> print(xmltodict.unparse(mydict, pretty=True, expand_iter="coord"))
<?xml version="1.0" encoding="utf-8"?>
<line>
        <points>
                <coord>1</coord>
                <coord>5</coord>
        </points>
        <points>
                <coord>2</coord>
                <coord>6</coord>
        </points>
</line>
```

## Ok, how do I get it?

### Using pypi

You just need to

```sh
$ pip install xmltodict
```

### Using conda

For installing `xmltodict` using Anaconda/Miniconda (*conda*) from the 
[conda-forge channel][#xmltodict-conda] all you need to do is:

[#xmltodict-conda]: https://anaconda.org/conda-forge/xmltodict

```sh
$ conda install -c conda-forge xmltodict
```

### RPM-based distro (Fedora, RHEL, …)

There is an [official Fedora package for xmltodict](https://apps.fedoraproject.org/packages/python-xmltodict).

```sh
$ sudo yum install python-xmltodict
```

### Arch Linux

There is an [official Arch Linux package for xmltodict](https://www.archlinux.org/packages/community/any/python-xmltodict/).

```sh
$ sudo pacman -S python-xmltodict
```

### Debian-based distro (Debian, Ubuntu, …)

There is an [official Debian package for xmltodict](https://tracker.debian.org/pkg/python-xmltodict).

```sh
$ sudo apt install python-xmltodict
```

### FreeBSD

There is an [official FreeBSD port for xmltodict](https://svnweb.freebsd.org/ports/head/devel/py-xmltodict/).

```sh
$ pkg install py36-xmltodict
```

### openSUSE/SLE (SLE 15, Leap 15, Tumbleweed)

There is an [official openSUSE package for xmltodict](https://software.opensuse.org/package/python-xmltodict).

```sh
# Python2
$ zypper in python2-xmltodict

# Python3
$ zypper in python3-xmltodict
```
