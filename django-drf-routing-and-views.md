# 📘 Django & DRF: Routing and Views

A study guide to `urlpatterns`, `router.register()`, `APIView` and `ModelViewSet`.

## 📑 Contents

1. [`urlpatterns` vs `router.register()`](#1-urlpatterns-vs-routerregister)
2. [`APIView` vs `ModelViewSet`](#2-apiview-vs-modelviewset)
3. [Quick cheat sheet](#3-quick-cheat-sheet)

---

## 1. `urlpatterns` vs `router.register()`

- **`urlpatterns`** is core Django. It is the list where every URL is mapped to a view.
- **`router.register()`** comes from **Django REST Framework (DRF)**. It generates a group of URL patterns for a ViewSet, so you don't write them by hand.

### 1.1 `urlpatterns`: you write each route

```python
# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("about/", views.about),                        # function view
    path("books/", views.BookListView.as_view()),       # class-based view
    path("books/<int:pk>/", views.BookDetailView.as_view()),
]
```

One `path()` maps one URL pattern to one view. That view can still handle several HTTP methods.

### 1.2 `router.register()`: routes are generated

```python
# views.py
from rest_framework import viewsets
from .models import Book
from .serializers import BookSerializer

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

```python
# urls.py
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from .views import BookViewSet

router = DefaultRouter()
router.register("books", BookViewSet, basename="book")

urlpatterns = [
    path("api/", include(router.urls)),
]
```

That single `register` call gives you:

| Method | URL             | ViewSet action   |
|--------|-----------------|------------------|
| GET    | `/api/books/`   | `list`           |
| POST   | `/api/books/`   | `create`         |
| GET    | `/api/books/1/` | `retrieve`       |
| PUT    | `/api/books/1/` | `update`         |
| PATCH  | `/api/books/1/` | `partial_update` |
| DELETE | `/api/books/1/` | `destroy`        |

> 💡 The router doesn't replace `urlpatterns`. It builds a list (`router.urls`) that you plug into it.

### 1.3 Custom endpoints on a ViewSet

Use `@action`, and the router picks it up automatically:

```python
from rest_framework.decorators import action
from rest_framework.response import Response

class BookViewSet(viewsets.ModelViewSet):
    ...

    @action(detail=True, methods=["post"])
    def publish(self, request, pk=None):   # POST /api/books/1/publish/
        book = self.get_object()
        book.published = True              # assumes this field exists
        book.save()
        return Response({"status": "published"})
```

- `detail=True`: the URL acts on **one object**.
- `detail=False`: the URL acts on the **collection**, as in `/api/books/recent/`.

### 1.4 When to use which

| Situation                                 | Use                                        |
|-------------------------------------------|--------------------------------------------|
| Standard CRUD on a model                  | `router.register` + `ModelViewSet`         |
| Read-only API                             | `router.register` + `ReadOnlyModelViewSet` |
| Login, logout, health check, webhooks     | `path()`                                   |
| HTML pages with templates                 | `path()`                                   |
| `APIView` or generic views                | `path()` (routers only accept ViewSets)    |

Most real projects mix both:

```python
urlpatterns = [
    path("api/", include(router.urls)),        # CRUD resources
    path("api/login/", LoginView.as_view()),   # one-off endpoint
]
```

> ✅ **Rule of thumb:** if it's a resource you create, read, update and delete, use a router. If it's a single specific operation, use `path()`.

---

## 2. `APIView` vs `ModelViewSet`

- **`APIView`** makes you **write each HTTP method yourself**.
- **`ModelViewSet`** **gives you full CRUD ready-made**.

Both are from DRF, and `ModelViewSet` is built on top of `APIView`. The examples below use the same `Book` model and `BookSerializer`.

### 2.1 `APIView`: you write the logic

```python
from django.shortcuts import get_object_or_404
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status

class BookListView(APIView):
    def get(self, request):
        books = Book.objects.all()
        return Response(BookSerializer(books, many=True).data)

    def post(self, request):
        serializer = BookSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        serializer.save()
        return Response(serializer.data, status=status.HTTP_201_CREATED)

class BookDetailView(APIView):
    def get(self, request, pk):
        book = get_object_or_404(Book, pk=pk)
        return Response(BookSerializer(book).data)

    def delete(self, request, pk):
        get_object_or_404(Book, pk=pk).delete()
        return Response(status=status.HTTP_204_NO_CONTENT)

    # put() and patch() would also be written by hand
```

```python
urlpatterns = [
    path("books/", BookListView.as_view()),
    path("books/<int:pk>/", BookDetailView.as_view()),
]
```

### 2.2 `ModelViewSet`: CRUD is built in

```python
from rest_framework import viewsets

class BookViewSet(viewsets.ModelViewSet):
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

```python
router = DefaultRouter()
router.register("books", BookViewSet)
urlpatterns = router.urls
```

This handles list, create, retrieve, update, partial update and delete. You customize it by overriding hooks:

```python
class BookViewSet(viewsets.ModelViewSet):
    serializer_class = BookSerializer

    def get_queryset(self):
        # assumes Book has an owner field and the user is logged in
        return Book.objects.filter(owner=self.request.user)

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)
```

> ⚠️ **Note:** this version has no `queryset` attribute, so the router can't work out a name for it. Register it with `basename`:
> `router.register("books", BookViewSet, basename="book")`

### 2.3 Comparison

|                    | `APIView`                          | `ModelViewSet`                                                  |
|--------------------|------------------------------------|-----------------------------------------------------------------|
| Methods you define | `get`, `post`, `put`, `delete`     | `list`, `create`, `retrieve`, `update`, `destroy` (inherited)   |
| URLs               | `path()`                           | usually `router.register()`                                     |
| Code amount        | More                               | Very little                                                     |
| Control            | Explicit and easy to follow        | Much happens behind the scenes                                  |

### 2.4 When to use which

- Use **`ModelViewSet`** for standard CRUD on one model, such as books, products or comments.
- Use **`APIView`** when the endpoint isn't really CRUD: login, payment processing, dashboard stats, calling a third-party API, or a workflow that touches several models.

### 2.5 The middle option: generic views

Use these when you only need some operations:

```python
from rest_framework import generics

class BookListCreateView(generics.ListCreateAPIView):   # only GET and POST
    queryset = Book.objects.all()
    serializer_class = BookSerializer
```

> 🎯 **Learning tip:** write one resource with `APIView` first, then rewrite it with `ModelViewSet`. You'll see exactly what DRF is doing for you.

---

## 3. Quick cheat sheet

| You need                 | View                   | Routing             |
|--------------------------|------------------------|---------------------|
| Full CRUD                | `ModelViewSet`         | `router.register()` |
| Read only (list, detail) | `ReadOnlyModelViewSet` | `router.register()` |
| Only some operations     | Generic views          | `path()`            |
| Custom logic             | `APIView`              | `path()`            |
| HTML page                | Django view            | `path()`            |
