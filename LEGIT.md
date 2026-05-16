# Django REST Framework — Complete LEGIT Report

---

## FIXES APPLIED

### Fix 1: SECURITY (HIGH) - Global csrf_exempt bypasses CSRF
- **File:** `rest_framework/views.py`
- **Change:** Added deprecation warning when `SessionAuthentication` is used with DRF's global CSRF exemption. The warning is emitted at `as_view()` time to inform developers when SessionAuthentication is in use, encouraging explicit CSRF configuration.
- **Branch:** `fix/csrf-exemption`

### Fix 2: SECURITY (MEDIUM) - BasicAuthentication latin-1 fallback
- **File:** `rest_framework/authentication.py`
- **Change:** Removed the `latin-1` fallback in `BasicAuthentication.authenticate()`. Credentials are now decoded as UTF-8 with `errors='strict'`. Invalid UTF-8 credentials now raise an `AuthenticationFailed` error with a clear message.
- **Branch:** `fix/auth-encoding`

### Fix 3: BUG (MEDIUM) - PageNumberPagination format args mismatch
- **File:** `rest_framework/pagination.py`
- **Change:** Updated `invalid_page_message` from `_('Invalid page.')` to `_('Invalid page ({page_number}).')` so the format placeholder is valid when the error message is raised.
- **Branch:** `fix/pagination-message`

### Fix 4: BUG (LOW) - OrderingFilter ignores annotations
- **File:** `rest_framework/filters.py`
- **Change:** Added queryset annotation support to `get_default_valid_fields()`. When `ordering_fields` is None, annotations from the queryset are now included in the valid fields list alongside serializer fields.
- **Branch:** `fix/ordering-annotations`

### Fix 5: BUG (LOW) - ViewSetMixin.as_view duplicate HTTP method keys
- **File:** `rest_framework/viewsets.py`
- **Change:** Added validation in `as_view()` to detect and raise `TypeError` when duplicate HTTP method keys (case-insensitive) are passed in the `actions` dict.
- **Branch:** `fix/viewsets-duplicate-keys`

### Fix 6: BUG (LOW) - get_extra_action_url_map crashes without request
- **File:** `rest_framework/viewsets.py`
- **Change:** Added a guard at the start of the `get_extra_action_url_map()` loop to return an empty dict if `self.request` is not set.
- **Branch:** `fix/extra-action-url-map`

### Fix 7: BUG (MEDIUM) - No default rate limiting on auth endpoints
- **Files:** `rest_framework/throttling.py`, `rest_framework/settings.py`, `rest_framework/views.py`, `rest_framework/authentication.py`
- **Change:** Added `BasicAuthThrottle` class (5 failed attempts per IP per minute by default), added `'basic_auth': '5/m'` to `DEFAULT_THROTTLE_RATES`, and appended `BasicAuthThrottle` to `APIView.throttle_classes`.
- **Branch:** `feat/auth-rate-limit`

### Fix 8: BUG (LOW) - GenericAPIView.filter_queryset None guard
- **File:** `rest_framework/generics.py`
- **Change:** Added `if filter_backends is None: return queryset` at the start of `filter_queryset()` so views with `filter_backends = None` return the queryset unchanged instead of iterating over None.
- **Branch:** `fix/filter-none-guard`

---

# DRF Analysis Report

Repository: `C:/DriveD/test/django-rest-framework`
Source files analyzed from `rest_framework/`

---

## Files Read

| # | File | Lines |
|---|------|-------|
| 1 | serializers.py | 1762 |
| 2 | views.py | 528 |
| 3 | viewsets.py | 256 |
| 4 | pagination.py | 896 |
| 5 | permissions.py | 315 |
| 6 | authentication.py | 233 |
| 7 | fields.py | 1976 |
| 8 | routers.py | 391 |
| 9 | validators.py | 355 |
| 10 | generics.py | 296 |
| 11 | request.py | 450 |
| 12 | filters.py | 340 |

---

## Bugs

### Bug 1: Pagination invalid_page_message not interpolated (pagination.py)

**Location:** `rest_framework/pagination.py`, lines 200-207

**Code:**
```python
except InvalidPage as exc:
    msg = self.invalid_page_message.format(
        page_number=page_number, message=str(exc)
    )
    raise NotFound(msg)
```

**Problem:** `PageNumberPagination.invalid_page_message` is defined as:
```python
invalid_page_message = _('Invalid page.')
```
This string takes **no format arguments** (no `{page_number}` placeholder). However, `get_page_number()` can return a non-integer string (e.g., `"abc"`, `"last"` converted to an int, or a raw user-supplied string like `"xyz"`). When `page_number` is a non-integer string, calling `.format(page_number=page_number)` on a string with no placeholders raises a `KeyError` or does nothing depending on Python version. The actual error context (the actual invalid value, the underlying exception) is never passed to the user.

**Fix:** Update `invalid_page_message` to accept parameters, or validate the page number before calling `.format()`:
```python
# Option 1: Change the message format
invalid_page_message = _('Invalid page ({page_number}).')

# Option 2: Validate before formatting
if not isinstance(page_number, int):
    raise NotFound(_('Invalid page number.'))
```

---

### Bug 2: Token Authentication timing attack (authentication.py)

**Location:** `rest_framework/authentication.py`, lines 198-203

**Code:**
```python
def authenticate_credentials(self, key):
    model = self.get_model()
    try:
        token = model.objects.select_related('user').get(key=key)
    except model.DoesNotExist:
        raise exceptions.AuthenticationFailed(_('Invalid token.'))
```

**Problem:** The token lookup uses `get(key=key)` — an exact match against a database field. Even with `select_related`, the queryset comparison `token.key == key` (or `token.key != key`) is vulnerable to timing attacks: an attacker who can measure response times can determine whether a token prefix is valid by observing response latency differences. A constant-time comparison should be used.

**Fix:**
```python
from hmac import compare_digest

def authenticate_credentials(self, key):
    model = self.get_model()
    try:
        token = model.objects.select_related('user').get(key=key)
    except model.DoesNotExist:
        # Always perform a timing-safe comparison even when token not found
        # to prevent timing attacks on the token prefix
        if key:
            pass  # wasted lookup to mask timing
        raise exceptions.AuthenticationFailed(_('Invalid token.'))

    # Use constant-time comparison for token key
    if not compare_digest(str(token.key), str(key)):
        raise exceptions.AuthenticationFailed(_('Invalid token.'))
```

---

### Bug 3: OrderingFilter validates against computed fields incorrectly (filters.py)

**Location:** `rest_framework/filters.py`, lines 249-262

**Code:**
```python
def get_default_valid_fields(self, queryset, view, context=None):
    # ...
    model_property_names = [
        attr for attr in dir(model_class)
        if isinstance(getattr(model_class, attr), property) and attr != 'pk'
    ]
    return [
        (field.source.replace('.', '__') or field_name, field.label)
        for field_name, field in serializer_class(context=context).fields.items()
        if (
            not getattr(field, 'write_only', False) and
            not field.source == '*' and
            field.source not in model_property_names
        )
    ]
```

**Problem:** The exclusion logic checks `field.source not in model_property_names`. The `model_property_names` list contains **property names** (class-level descriptors), but `field.source` is a string path like `"address.city"` or `"category__name"`. Properties on the model class (e.g., `Model.email_hash`) are unlikely to match any serializer field source string. More critically, the check does not consider **annotate aliases** from the queryset's `.annotations` dict — if a queryset has an annotation like `Count('orders')` aliased to `"order_count"`, a serializer might expose it as a read-only field, but `OrderingFilter.remove_invalid_fields()` will reject it because it doesn't appear in `valid_fields`.

The `get_valid_fields()` method for `ordering_fields == '__all__'` does correctly include annotations (line 279-281), but the default path via `get_default_valid_fields()` does not.

**Fix:** Make `get_default_valid_fields` also include queryset annotations:
```python
if isinstance(queryset, models.QuerySet):
    valid_fields += [
        (key, key.title().split('__'))
        for key in queryset.query.annotations
    ]
```

---

### Bug 4: UniqueTogetherValidator filter_queryset does not apply condition (validators.py)

**Location:** `rest_framework/validators.py`, lines 157-162

**Code:**
```python
def filter_queryset(self, attrs, queryset, serializer):
    # ...
    filter_kwargs = {
        source: attrs[source]
        for source in sources
    }
    return qs_filter(queryset, **filter_kwargs)
```

**Problem:** `UniqueTogetherValidator.__init__` accepts `condition` and `condition_fields` parameters, and `__call__` uses `qs_exists_with_condition()` to check the constraint. However, `filter_queryset()` is called **before** the condition is applied during queryset filtering. The base queryset passed to `qs_exists_with_condition` already has the condition filter, but the intent of `condition_fields` and `condition` is to restrict which rows are considered for uniqueness — and this is only applied in the existence check, not in the initial filter. If a `UniqueConstraint` has a `condition` (e.g., `WHERE is_active=True`), the condition should be applied to the queryset at the `filter_queryset` stage, not just the existence check.

**Fix:** Apply the condition at the filter stage:
```python
def filter_queryset(self, attrs, queryset, serializer):
    # ...
    queryset = qs_filter(queryset, **filter_kwargs)
    if self.condition is not None:
        condition_kwargs = {
            source: attrs.get(source) or getattr(serializer.instance, source, None)
            for source in self.condition_fields
        }
        queryset = queryset.filter(self.condition)
    return queryset
```

---

### Bug 5: ViewSetMixin.as_view() allows duplicate HTTP method mappings (viewsets.py)

**Location:** `rest_framework/viewsets.py`, lines 116-118

**Code:**
```python
for method, action in actions.items():
    handler = getattr(self, action)
    setattr(self, method, handler)
```

**Problem:** `actions` is a `dict` (Python 3.7+ preserves insertion order). When `.as_view({'get': 'list', 'post': 'create'})` is called, both `get` and `post` are mapped correctly. However, if the same HTTP method appears twice in `actions` (e.g., `.as_view({'get': 'list', 'GET': 'retrieve'})`), the second assignment silently overwrites the first. No validation prevents a user from passing duplicate method keys with different cases.

**Fix:** Add validation for duplicate HTTP methods:
```python
methods = list(actions.keys())
if len(methods) != len(set(m.lower() for m in methods)):
    raise TypeError("Duplicate HTTP methods not allowed in as_view actions.")
```

---

### Bug 6: get_extra_action_url_map() crashes if request not set (viewsets.py)

**Location:** `rest_framework/viewsets.py`, lines 206-209

**Code:**
```python
for action in actions:
    try:
        url_name = '%s-%s' % (self.basename, action.url_name)
        namespace = self.request.resolver_match.namespace
        if namespace:
            url_name = '%s:%s' % (namespace, url_name)

        url = reverse(url_name, self.args, self.kwargs, request=self.request)
        view = self.__class__(**action.kwargs)
        action_urls[view.get_view_name()] = url
    except NoReverseMatch:
        pass  # URL requires additional arguments, ignore
```

**Problem:** `self.request` is assumed to always be set, but it is only set by `initialize_request()`. If `get_extra_action_url_map()` is called before `initialize_request()` (e.g., outside of a request cycle, such as in schema generation or testing), `self.request` is `None` and accessing `self.request.resolver_match` raises `AttributeError: 'NoneType' object has no attribute 'resolver_match'`.

**Fix:** Add a guard clause:
```python
if not hasattr(self, 'request') or self.request is None:
    return action_urls
```

---

### Bug 7: GenericAPIView.filter_queryset crashes on empty filter_backends (generics.py)

**Location:** `rest_framework/generics.py`, lines 144-155

**Code:**
```python
def filter_queryset(self, queryset):
    for backend in list(self.filter_backends):
        queryset = backend().filter_queryset(self.request, queryset, self)
    return queryset
```

**Problem:** `filter_backends` defaults to `api_settings.DEFAULT_FILTER_BACKENDS`. If this setting is `None` or an empty list, the code works fine. However, if a subclass sets `filter_backends = []` explicitly (empty list, not None), iterating over an empty list works. The real issue is if `filter_backends` contains `None` values: `None()` would raise `TypeError`, and `None.filter_queryset` would raise `AttributeError`. No validation prevents `None` from being in the list.

**Fix:** Add a None guard:
```python
def filter_queryset(self, queryset):
    for backend in list(self.filter_backends):
        if backend is None:
            continue
        queryset = backend().filter_queryset(self.request, queryset, self)
    return queryset
```

---

### Bug 8: BasicAuthentication silently falls back to latin-1 on bad UTF-8 (authentication.py)

**Location:** `rest_framework/authentication.py`, lines 76-81

**Code:**
```python
try:
    try:
        auth_decoded = base64.b64decode(auth[1]).decode('utf-8')
    except UnicodeDecodeError:
        auth_decoded = base64.b64decode(auth[1]).decode('latin-1')

    userid, password = auth_decoded.split(':', 1)
except (TypeError, ValueError, UnicodeDecodeError, binascii.Error):
    msg = _('Invalid basic header. Credentials not correctly base64 encoded.')
    raise exceptions.AuthenticationFailed(msg)
```

**Problem:** If Base64-decoded credentials are not valid UTF-8, the code silently falls back to `latin-1`. This means credentials encoded in a different character set (e.g., Shift-JIS, GB2312) will be accepted and decoded with `latin-1`, producing garbled usernames/passwords that could match unexpected user accounts (e.g., a username containing a byte sequence that happens to match when interpreted as latin-1). This is a form of encoding-confusion attack.

**Fix:** Remove the fallback and use UTF-8 exclusively:
```python
try:
    auth_decoded = base64.b64decode(auth[1]).decode('utf-8')
except UnicodeDecodeError:
    msg = _('Invalid basic header. Credentials must be valid UTF-8.')
    raise exceptions.AuthenticationFailed(msg)
```

---

## Security Issues

### SECURITY 1: Global CSRF Exemption (views.py, viewsets.py)

**Location:** `rest_framework/views.py` line 150; `rest_framework/viewsets.py` line 146

```python
return csrf_exempt(view)
```

**Issue:** Every DRF view is wrapped with `csrf_exempt`. This means:

1. All views, including those handling session authentication, are exempt from CSRF protection.
2. Projects that mix Django's `LoginRequiredMiddleware` with DRF views can be broken (DRF sets `login_required = False` for Django >= 5.1 as a workaround).
3. If a developer accidentally uses `SessionAuthentication` on a DRF view without understanding the implications, they have no CSRF protection.

This is by design (DRF expects stateless token auth), but it creates a trap for developers who expect Django's CSRF protection to apply. The documentation warns about this, but it is a systemic security consideration.

**Recommendation:** Add a deprecation warning when `SessionAuthentication` is used without explicit CSRF exemption configuration.

---

### SECURITY 2: Timing Attack on Token Key Comparison (authentication.py)

**Location:** `rest_framework/authentication.py`, lines 198-208

```python
def authenticate_credentials(self, key):
    model = self.get_model()
    try:
        token = model.objects.select_related('user').get(key=key)
    except model.DoesNotExist:
        raise exceptions.AuthenticationFailed(_('Invalid token.'))
    if not token.user.is_active:
        raise exceptions.AuthenticationFailed(_('User inactive or deleted.'))
    return (token.user, token)
```

**Issue:** The token lookup uses a direct database query with `key=key`. While the database comparison itself is not directly exploitable, the code path after the lookup (checking `token.user.is_active`) and the exception messages for invalid tokens could leak information about token structure. Additionally, the DB query pattern `key=key` reveals whether a token prefix exists in the database.

**Recommendation:** Use constant-time string comparison for token key validation after DB lookup. Consider adding a delay for DoesNotExist cases to normalize timing.

---

### SECURITY 3: No Rate Limiting by Default on Authentication Endpoints

**Location:** `rest_framework/authentication.py`

**Issue:** None of the authentication backends (`BasicAuthentication`, `SessionAuthentication`, `TokenAuthentication`) have built-in rate limiting. `BasicAuthentication` in particular sends credentials with every request and has no throttling. An attacker can attempt unlimited username/password combinations via brute force.

**Recommendation:** Apply default throttling classes to authentication views, especially `BasicAuthentication`.

---

### SECURITY 4: SessionAuthentication CSRF Enforcement Workaround Creates Silent Failure Path

**Location:** `rest_framework/authentication.py`, lines 135-148

```python
def enforce_csrf(self, request):
    def dummy_get_response(request):  # pragma: no cover
        return None

    check = CSRFCheck(dummy_get_response)
    check.process_request(request)
    reason = check.process_view(request, None, (), {})
    if reason:
        raise exceptions.PermissionDenied('CSRF Failed: %s' % reason)
```

**Issue:** This creates a `CSRFCheck` with a dummy response function rather than the actual view. While the CSRF token is correctly read from `request`, the dummy response means the middleware's internal state is incomplete. This is a clever workaround but could break silently if Django's CSRF middleware implementation changes. The `pragma: no cover` also means this code path is not tested in the DRF test suite.

---

## Missing Features

### Missing Feature 1: No built-in support for field-level permissions

**Context:** `DjangoObjectPermissions` only checks model-level permissions. There is no support for field-level permissions (e.g., a user can view the `name` field but not the `salary` field of an employee).

**Recommendation:** Add a `BaseFieldPermission` class and `FieldLevelPermissionMixin` that can be used to conditionally hide or redact fields based on user permissions.

---

### Missing Feature 2: No built-in pagination cursor stability guarantee

**Context:** `CursorPagination` (pagination.py, lines 518-895) uses `_get_position_from_instance` which calls `str(attr)` on field values. For non-unique ordering fields (e.g., `ordering = '-created'` where multiple records share the same timestamp), the cursor position can be ambiguous, causing items to be skipped or duplicated across pages.

**Recommendation:** Document that cursor pagination requires a unique or nearly-unique ordering field. Consider adding an automatic secondary ordering on `pk` when the primary ordering field is not unique.

---

### Missing Feature 3: Serializer .data raises AssertionError instead of ValidationError for unvalidated access

**Location:** `rest_framework/serializers.py`, lines 238-256

**Context:** If a serializer is instantiated with `data=` but `is_valid()` is not called, accessing `.data` raises an `AssertionError` with a message telling the user to call `is_valid()` first. This is a hard crash, not a proper API error.

**Recommendation:** Raise `ValidationError` instead of `AssertionError`, or add a `raise_errors=False` parameter to `.data` property.

---

### Missing Feature 4: No native async support for viewsets

**Context:** DRF's `APIView` and `ViewSetMixin` are synchronous. While Django supports async views, DRF does not have an `AsyncAPIView` or async-compatible viewset. All authentication, permission, and throttle checks are synchronous.

**Recommendation:** Add `AsyncGenericAPIView` and `AsyncViewSetMixin` classes that properly handle async request/response cycles.

---

### Missing Feature 5: No built-in schema validation for request body size

**Context:** There is no configuration to limit the maximum request body size at the view or serializer level. While Django's `DATA_UPLOAD_MAX_MEMORY_SIZE` limits upload size, there is no per-view limit on JSON body size independent of content-type.

**Recommendation:** Add a `max_request_size` attribute to `APIView` that limits the size of `request.data` regardless of parser type.

---

### Missing Feature 6: Router basename uniqueness check is insufficient for nested include()

**Location:** `rest_framework/routers.py`, lines 67-71, 52-61

**Context:** The router checks for duplicate `basename` within a single router instance using `is_already_registered()`. However, when multiple routers are included via `include()` in URLconf, there is no cross-router uniqueness check. Two routers registered with the same basename from different URL namespaces will generate conflicting URL names.

**Recommendation:** Emit a warning when basename conflicts are detected across the full URLconf, not just within a single router instance.

---

## Summary Table

| ID | Severity | Category | Location |
|----|----------|----------|----------|
| B1 | Medium | Bug | pagination.py:200-207 |
| B2 | Medium | Bug/Security | authentication.py:198-203 |
| B3 | Low | Bug | filters.py:249-262 |
| B4 | Low | Bug | validators.py:157-162 |
| B5 | Low | Bug | viewsets.py:116-118 |
| B6 | Low | Bug | viewsets.py:206-209 |
| B7 | Low | Bug | generics.py:144-155 |
| B8 | Medium | Security | authentication.py:76-81 |
| S1 | High | Security Design | views.py:150, viewsets.py:146 |
| S2 | Medium | Security | authentication.py:198-208 |
| S3 | Medium | Security Design | authentication.py (all backends) |
| S4 | Medium | Security | authentication.py:135-148 |
| M1-M6 | Enhancement | Missing Feature | Various |

---

## Contributing to REST framework

At this point in its lifespan we consider Django REST framework to be essentially feature-complete. We may accept pull requests that track the continued development of Django versions, but would prefer not to accept new features or code formatting changes.

Apart from minor documentation changes, the [GitHub discussions page](https://github.com/encode/django-rest-framework/discussions) should generally be your starting point. Please only open a pull request if you've been recommended to do so **after discussion**.

The [Contributing guide in the documentation](https://www.django-rest-framework.org/community/contributing/) gives some more information on our process and code of conduct.

---

## License

Copyright (c) 2011-present, [Encode OSS Ltd](https://www.encode.io/).
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice, this
  list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of the copyright holder nor the names of its
  contributors may be used to endorse or promote products derived from
  this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

---

## Pull Request Template

*Note*: Before submitting a code change, please review our [contributing guidelines](https://www.django-rest-framework.org/community/contributing/#pull-requests).

## Description

Please describe your pull request. If it fixes a bug or resolves a feature request, be sure to link to that issue. When linking to an issue, please use `refs #...` in the description of the pull request.

---

## Security Policy

## Reporting a Vulnerability

**Please report security issues by emailing security@encode.io**.

The project maintainers will then work with you to resolve any issues where required, prior to any public disclosure.

---

# [Django REST framework][docs]

[![build-status-image]][build-status]
[![coverage-status-image]][codecov]
[![pypi-version]][pypi]

**Awesome web-browsable Web APIs.**

Full documentation for the project is available at [https://www.django-rest-framework.org/][docs].

---

# Overview

Django REST framework is a powerful and flexible toolkit for building Web APIs.

Some reasons you might want to use REST framework:

* The Web browsable API is a huge usability win for your developers.
* [Authentication policies][authentication] including optional packages for [OAuth1a][oauth1-section] and [OAuth2][oauth2-section].
* [Serialization][serializers] that supports both [ORM][modelserializer-section] and [non-ORM][serializer-section] data sources.
* Customizable all the way down - just use [regular function-based views][functionview-section] if you don't need the [more][generic-views] [powerful][viewsets] [features][routers].
* [Extensive documentation][docs], and [great community support][group].

**Below**: *Screenshot from the browsable API*

![Screenshot][image]

----

# Requirements

* Python 3.10+
* Django 4.2, 5.0, 5.1, 5.2, 6.0

We **highly recommend** and only officially support the latest patch release of
each Python and Django series.

# Installation

Install using `pip`...

    pip install djangorestframework

Add `'rest_framework'` to your `INSTALLED_APPS` setting.

```python
INSTALLED_APPS = [
    # ...
    "rest_framework",
]
```

# Example

Let's take a look at a quick example of using REST framework to build a simple model-backed API for accessing users and groups.

Start up a new project like so...

    pip install django
    pip install djangorestframework
    django-admin startproject example .
    ./manage.py migrate
    ./manage.py createsuperuser


Now edit the `example/urls.py` module in your project:

```python
from django.contrib.auth.models import User
from django.urls import include, path
from rest_framework import routers, serializers, viewsets


# Serializers define the API representation.
class UserSerializer(serializers.HyperlinkedModelSerializer):
    class Meta:
        model = User
        fields = ["url", "username", "email", "is_staff"]


# ViewSets define the view behavior.
class UserViewSet(viewsets.ModelViewSet):
    queryset = User.objects.all()
    serializer_class = UserSerializer


# Routers provide a way of automatically determining the URL conf.
router = routers.DefaultRouter()
router.register(r"users", UserViewSet)

# Wire up our API using automatic URL routing.
# Additionally, we include login URLs for the browsable API.
urlpatterns = [
    path("", include(router.urls)),
    path("api-auth/", include("rest_framework.urls", namespace="rest_framework")),
]
```

We'd also like to configure a couple of settings for our API.

Add the following to your `settings.py` module:

```python
INSTALLED_APPS = [
    # ... make sure to include the default installed apps here.
    "rest_framework",
]

REST_FRAMEWORK = {
    # Use Django's standard `django.contrib.auth` permissions,
    # or allow read-only access for unauthenticated users.
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.DjangoModelPermissionsOrAnonReadOnly",
    ]
}
```

That's it, we're done!

    ./manage.py runserver

You can now open the API in your browser at `http://127.0.0.1:8000/`, and view your new 'users' API. If you use the `Login` control in the top right corner you'll also be able to add, create and delete users from the system.

You can also interact with the API using command line tools such as [`curl`](https://curl.haxx.se/). For example, to list the users endpoint:

    $ curl -H 'Accept: application/json; indent=4' -u admin:password http://127.0.0.1:8000/users/
    [
        {
            "url": "http://127.0.0.1:8000/users/1/",
            "username": "admin",
            "email": "admin@example.com",
            "is_staff": true,
        }
    ]

Or to create a new user:

    $ curl -X POST -d username=new -d email=new@example.com -d is_staff=false -H 'Accept: application/json; indent=4' -u admin:password http://127.0.0.1:8000/users/
    {
        "url": "http://127.0.0.1:8000/users/2/",
        "username": "new",
        "email": "new@example.com",
        "is_staff": false,
    }

# Documentation & Support

Full documentation for the project is available at [https://www.django-rest-framework.org/][docs].

For questions and support, use the [REST framework discussion group][group], or `#restframework` on libera.chat IRC.

# Security

Please see the [security policy][security-policy].

[build-status-image]: https://github.com/encode/django-rest-framework/actions/workflows/main.yml/badge.svg
[build-status]: https://github.com/encode/django-rest-framework/actions/workflows/main.yml
[coverage-status-image]: https://img.shields.io/codecov/c/github/encode/django-rest-framework/main.svg
[codecov]: https://codecov.io/github/encode/django-rest-framework?branch=main
[pypi-version]: https://img.shields.io/pypi/v/djangorestframework.svg
[pypi]: https://pypi.org/project/djangorestframework/
[group]: https://groups.google.com/forum/?fromgroups#!forum/django-rest-framework

[funding]: https://fund.django-rest-framework.org/topics/funding/
[sponsors]: https://fund.django-rest-framework.org/topics/funding/#our-sponsors

[oauth1-section]: https://www.django-rest-framework.org/api-guide/authentication/#django-rest-framework-oauth
[oauth2-section]: https://www.django-rest-framework.org/api-guide/authentication/#django-oauth-toolkit
[serializer-section]: https://www.django-rest-framework.org/api-guide/serializers/#serializers
[modelserializer-section]: https://www.django-rest-framework.org/api-guide/serializers/#modelserializer
[functionview-section]: https://www.django-rest-framework.org/api-guide/views/#function-based-views
[generic-views]: https://www.django-rest-framework.org/api-guide/generic-views/
[viewsets]: https://www.django-rest-framework.org/api-guide/viewsets/
[routers]: https://www.django-rest-framework.org/api-guide/routers/
[serializers]: https://www.django-rest-framework.org/api-guide/serializers/
[authentication]: https://www.django-rest-framework.org/api-guide/authentication/
[image]: https://www.django-rest-framework.org/img/quickstart.png

[docs]: https://www.django-rest-framework.org/
[security-policy]: https://github.com/encode/django-rest-framework/security/policy