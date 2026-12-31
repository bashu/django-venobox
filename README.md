# django-venobox

[![PyPI version](https://badge.fury.io/py/django-venobox.svg)](https://badge.fury.io/py/django-venobox)
[![Python versions](https://img.shields.io/pypi/pyversions/django-venobox.svg)](https://pypi.python.org/pypi/django-venobox/)
[![Django versions](https://img.shields.io/pypi/djversions/django-venobox.svg)](https://pypi.python.org/pypi/django-venobox/)
[![Tests](https://github.com/bashu/django-venobox/actions/workflows/test.yml/badge.svg)](https://github.com/bashu/django-venobox/actions/workflows/test.yml)

This is a [Django](https://www.djangoproject.com/) integration of [VenoBox](https://veno.es/venobox/), a lightbox for images, galleries and ajax pages. It doesn't need jQuery.

## Installation

First install the module, preferably in a virtual environment. It can be installed from PyPI:

```shell
pip install django-venobox
```

## Setup

Add `venobox` to `INSTALLED_APPS`:

```python
INSTALLED_APPS += ("venobox",)
```

Be sure you have the `django.template.context_processors.request` processor

```python
TEMPLATES = [
    {
        ...
        "OPTIONS": {
            "context_processors": [
                ...
                "django.template.context_processors.request",
            ],
        },
    },
]
```

add the middleware that restores `request.is_ajax()`, removed in Django 4.0

```python
MIDDLEWARE += [
    "venobox.middleware.AjaxMiddleware",
]
```

It treats a request as ajax when it has `X-Requested-With: XMLHttpRequest` or
`Sec-Fetch-Dest: empty`. VenoBox does not send the former, and browsers send the latter
only over HTTPS and on `localhost`; otherwise `request.is_ajax()` is false.

Then just include `venobox` templates

```html+django
{% include "venobox/venobox_css.html" %} {# Before the closing head tag #}
{% include "venobox/venobox_js.html" %} {# Before the closing body tag #}
```

When deploying on production server, don't forget to run:

```shell
python manage.py collectstatic
```

## Usage

### Images

Add `class="venobox"` to a link to an image. Links with the same `data-gall` value form a gallery

```html+django
<a data-gall="images" href="{% static 'images/photo.jpg' %}" class="venobox">Click here</a>
```

### Ajax pages

Extend base template for ajax requests

```html+django
{% extends request.is_ajax|yesno:"venobox/base.html,base.html" %}
```

Add `class="venobox"` to a link, and set the href to a page you want to display

```html+django
<a data-vbtype="ajax" href="{% url 'remote.html' %}" class="venobox">Click here</a>
```

Please see `example` application. This application is used to manually test the functionalities of this package. This also serves as a good example.

## Contributing

If you like this module, forked it, or would like to improve it, please let us know!
Pull requests are welcome too. :-)

## License

`django-venobox` is released under the BSD license.

The bundled VenoBox 2.2.1 is released under the MIT license, see [LICENSE](https://github.com/bashu/django-venobox/blob/develop/src/venobox/static/venobox/LICENSE).
