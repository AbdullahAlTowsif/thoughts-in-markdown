# Django Serializers --- Complete Notes

> A practical guide to Django REST Framework (DRF) serializers,
> explained by comparing them with Express.js, Zod, and Prisma.

## Table of contents

1.  [What is a serializer?](#1-what-is-a-serializer)
2.  [Express.js comparison](#2-expressjs-comparison)
3.  [Example Django model](#3-example-django-model)
4.  [Creating a ModelSerializer](#4-creating-a-modelserializer)
5.  [Serialization: model to Python
    data](#5-serialization-model-to-python-data)
6.  [Deserialization: incoming data to validated Python
    data](#6-deserialization-incoming-data-to-validated-python-data)
7.  [Custom validation](#7-custom-validation)
8.  [Updating existing records](#8-updating-existing-records)
9.  [Serializer vs ModelSerializer](#9-serializer-vs-modelserializer)
10. [JSON parsing, validation, and
    sanitization](#10-json-parsing-validation-and-sanitization)
11. [Complete request and response
    flows](#11-complete-request-and-response-flows)
12. [Important attributes and
    methods](#12-important-attributes-and-methods)
13. [Express-to-DRF cheat sheet](#13-express-to-drf-cheat-sheet)
14. [Common misunderstandings](#14-common-misunderstandings)
15. [Quick revision](#15-quick-revision)

------------------------------------------------------------------------

## 1. What is a serializer?

A **serializer** in Django REST Framework (DRF) converts complex
data---such as Django model instances and QuerySets---into Python-native
data types that can be rendered as JSON.

It also handles the reverse direction: it accepts incoming data,
validates it, and makes the validated Python data available for creating
or updating database records.

A serializer has two main responsibilities:

1.  **Serialization:** Django model instance / QuerySet → Python-native,
    JSON-compatible data.
2.  **Deserialization:** Incoming Python data → validation → validated
    Python data that can be used to create or update records.

A useful way to think about a DRF serializer is as a combination of:

-   Data validation (similar to Zod, Joi, or express-validator).
-   Data representation and transformation.
-   Model-to-response conversion.
-   Model create/update support when using `ModelSerializer`.

A serializer does not itself receive an HTTP request. The Django view
passes request data to it.

## 2. Express.js comparison

Suppose an Express application uses Prisma and Zod.

### Prisma model

``` prisma
model User {
  id    Int    @id @default(autoincrement())
  name  String
  email String @unique
  age   Int
}
```

### Zod validation and Express route

``` javascript
const userSchema = z.object({
  name: z.string(),
  email: z.string().email(),
  age: z.number().min(18)
});

app.post("/users", async (req, res) => {
  const validatedData = userSchema.parse(req.body);

  const user = await prisma.user.create({
    data: validatedData
  });

  res.json(user);
});
```

The Express application commonly uses:

``` javascript
app.use(express.json());
```

This middleware parses incoming JSON request bodies and makes the parsed
value available as `req.body`.

In DRF, the responsibilities are comparable but split across different
parts:

-   DRF's JSON parser parses the request body.
-   `request.data` provides the parsed request data.
-   The serializer validates and represents the data.
-   `serializer.save()` can create or update a model instance.
-   `Response(serializer.data)` returns serialized response data.

## 3. Example Django model

Create a model in `models.py`:

``` python
from django.db import models

class User(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)
    age = models.IntegerField()
```

This is conceptually similar to defining a Prisma model or a Mongoose
schema. The Django model describes the database-backed data structure.

## 4. Creating a ModelSerializer

Create a file named `serializers.py`:

``` python
from rest_framework import serializers
from .models import User

class UserSerializer(serializers.ModelSerializer):

    class Meta:
        model = User
        fields = '__all__'
```

### What is `ModelSerializer`?

`ModelSerializer` automatically generates serializer fields based on the
Django model.

For example:

  Django model field   Corresponding serializer field
  -------------------- --------------------------------
  `CharField`          `CharField`
  `EmailField`         `EmailField`
  `IntegerField`       `IntegerField`
  `BooleanField`       `BooleanField`
  `DateTimeField`      `DateTimeField`

### Understanding the `Meta` class

``` python
class Meta:
    model = User
    fields = '__all__'
```

-   `model = User`: tells the serializer which Django model it works
    with.
-   `fields = '__all__'`: includes all model fields in the serializer.

You can explicitly choose fields:

``` python
class Meta:
    model = User
    fields = ['id', 'name', 'email']
```

This is useful when you do not want to expose every model field through
the API. For example, a password hash or internal field should generally
not be exposed in an API response.

## 5. Serialization: model to Python data

Suppose a user already exists in the database.

``` python
user = User.objects.get(id=1)

serializer = UserSerializer(user)

print(serializer.data)
```

Example output:

``` python
{
    'id': 1,
    'name': 'Abdullah',
    'email': 'abdullah@gmail.com',
    'age': 24
}
```

The serializer received a Django model instance and represented it as
Python-native, JSON-compatible data.

This is the outgoing/representation direction.

### Express comparison

In Express with Prisma:

``` javascript
const user = await prisma.user.findUnique({
  where: { id: 1 }
});

res.json(user);
```

DRF makes the representation step explicit:

``` python
serializer = UserSerializer(user)
return Response(serializer.data)
```

The serializer controls which fields and values are exposed.

### Serializing multiple objects

If the database query returns multiple model instances, use `many=True`:

``` python
users = User.objects.all()

serializer = UserSerializer(users, many=True)

print(serializer.data)
```

`many=True` tells DRF that the input is a collection rather than a
single model instance.

## 6. Deserialization: incoming data to validated Python data

Suppose the client sends this JSON in a POST request:

``` json
{
  "name": "Abdullah",
  "email": "abdullah@gmail.com",
  "age": 24
}
```

In Express, request data is commonly accessed through:

``` javascript
req.body
```

In Django REST Framework, it is accessed through:

``` python
request.data
```

### Complete create-user view

``` python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from rest_framework import status

from .serializers import UserSerializer

@api_view(['POST'])
def create_user(request):

    serializer = UserSerializer(data=request.data)

    if serializer.is_valid():
        serializer.save()

        return Response(
            serializer.data,
            status=status.HTTP_201_CREATED
        )

    return Response(
        serializer.errors,
        status=status.HTTP_400_BAD_REQUEST
    )
```

### Step 1: Initialize the serializer

``` python
serializer = UserSerializer(data=request.data)
```

The `data=` keyword indicates that incoming data is being supplied for
validation and deserialization.

### Step 2: Validate the data

``` python
serializer.is_valid()
```

DRF checks the incoming values against the serializer's field rules and
validators.

For example:

-   Is `name` a valid string?
-   Is `email` a valid email address?
-   Is `age` a valid integer?
-   Does the email violate a uniqueness constraint?

If validation fails, access the errors using:

``` python
serializer.errors
```

Example error response:

``` json
{
  "email": [
    "user with this email address already exists."
  ]
}
```

A similar Express/Zod pattern is:

``` javascript
const result = userSchema.safeParse(req.body);

if (!result.success) {
  return res.status(400).json(result.error);
}
```

### Step 3: Access validated data

After successful validation:

``` python
serializer.validated_data
```

This contains the validated Python data, for example:

``` python
{
    'name': 'Abdullah',
    'email': 'abdullah@gmail.com',
    'age': 24
}
```

`validated_data` is not a JSON string. It is Python-native data,
commonly represented as a dictionary for a normal serializer.

### Step 4: Save the data

``` python
serializer.save()
```

For a `ModelSerializer`, DRF normally creates the model instance by
calling its `create()` implementation.

Conceptually, the operation is similar to:

``` python
User.objects.create(**serializer.validated_data)
```

The newly created model instance is available through:

``` python
serializer.instance
```

The serializer's `.save()` method must only be called after successful
validation.

## 7. Custom validation

You can add your own validation rules to a serializer.

### Field-level validation

Suppose users must be at least 18 years old.

``` python
class UserSerializer(serializers.ModelSerializer):

    class Meta:
        model = User
        fields = '__all__'

    def validate_age(self, value):
        if value < 18:
            raise serializers.ValidationError(
                "Age must be at least 18."
            )

        return value
```

DRF recognizes a method named `validate_<field_name>` as validation for
that specific field.

For example, custom email validation:

``` python
def validate_email(self, value):
    if not value.endswith("@gmail.com"):
        raise serializers.ValidationError(
            "Only Gmail addresses are allowed."
        )

    return value
```

The method receives the field value and must return the value if it is
valid. If invalid, it raises `serializers.ValidationError`.

### Object-level validation

Use `validate(self, data)` when a rule depends on multiple fields.

For example, suppose a registration serializer has both `password` and
`confirm_password`:

``` python
def validate(self, data):

    if data['password'] != data['confirm_password']:
        raise serializers.ValidationError(
            "Passwords do not match."
        )

    return data
```

This is called object-level validation.

Express comparison:

-   Field-level validation is similar to individual Zod field rules.
-   Object-level validation is similar to Zod's `.refine()` or
    cross-field validation.

Note: if a field is optional, write custom validation that handles its
possible absence appropriately. For example, use `data.get('password')`
where suitable.

## 8. Updating existing records

Suppose you want to update the name of a user.

### Express + Prisma

``` javascript
const updatedUser = await prisma.user.update({
  where: { id: 1 },
  data: { name: "New Name" }
});
```

### Django REST Framework

``` python
user = User.objects.get(id=1)

serializer = UserSerializer(
    user,
    data={"name": "New Name"},
    partial=True
)

if serializer.is_valid():
    serializer.save()
```

The arguments mean:

-   First positional argument, `user`: the existing model instance to
    update.
-   `data=...`: the incoming values.
-   `partial=True`: allows omitted required fields to remain unchanged.

Without `partial=True`, DRF normally expects all required serializer
fields for an update.

### Create vs update initialization

  ---------------------------------------------------------------------------------------------
  Code                                                      Meaning
  --------------------------------------------------------- -----------------------------------
  `UserSerializer(data=request.data)`                       Prepare to create a new object

  `UserSerializer(user, data=request.data)`                 Prepare to update an existing
                                                            object

  `UserSerializer(user, data=request.data, partial=True)`   Prepare a partial update
  ---------------------------------------------------------------------------------------------

A common API convention is to use PUT for a full update and PATCH for a
partial update. The view and serializer configuration determine the
exact behavior.

## 9. Serializer vs ModelSerializer

DRF provides both `Serializer` and `ModelSerializer`.

### Regular Serializer

``` python
class UserSerializer(serializers.Serializer):

    name = serializers.CharField(max_length=100)
    email = serializers.EmailField()
    age = serializers.IntegerField()

    def create(self, validated_data):
        return User.objects.create(**validated_data)
```

With a regular `Serializer`:

-   You define the fields manually.
-   You implement `create()` if you want to create an object.
-   You implement `update()` if you want to update an object.
-   You have more explicit control over the behavior.

### ModelSerializer

``` python
class UserSerializer(serializers.ModelSerializer):

    class Meta:
        model = User
        fields = '__all__'
```

With `ModelSerializer`:

-   Fields are generated from the model.
-   Standard model creation and update behavior is provided.
-   You write less boilerplate.
-   You can still customize fields, validation, `create()`, and
    `update()`.

  -----------------------------------------------------------------------
  Regular `Serializer`                `ModelSerializer`
  ----------------------------------- -----------------------------------
  Fields are defined manually         Fields can be generated from a
                                      Django model

  Implement `create()` when needed    Standard model `create()` is
                                      provided

  Implement `update()` when needed    Standard model `update()` is
                                      provided

  Useful for custom/non-model data    Useful for model-backed CRUD APIs
  structures                          

  More explicit control               Less boilerplate
  -----------------------------------------------------------------------

## 10. JSON parsing, validation, and sanitization

A key question is whether DRF serializers do both jobs that Express
developers associate with `express.json()` and Zod.

**The answer: not exactly. These are separate responsibilities.**

### Express

``` javascript
app.use(express.json());
```

This parses incoming JSON and makes the parsed data available as:

``` javascript
req.body
```

Then Zod validates the data:

``` javascript
const result = userSchema.safeParse(req.body);
```

### Django REST Framework

DRF uses parsers to parse request bodies. Its JSON parser handles JSON
requests, and the parsed data is available through:

``` python
request.data
```

The serializer then validates the parsed data:

``` python
serializer = UserSerializer(data=request.data)

if serializer.is_valid():
    serializer.save()
```

### Responsibility comparison

  -----------------------------------------------------------------------------
  Responsibility          Express.js              Django REST Framework
  ----------------------- ----------------------- -----------------------------
  Parse incoming JSON     `express.json()`        DRF `JSONParser`

  Access parsed request   `req.body`              `request.data`
  data                                            

  Validate incoming data  Zod / Joi               Serializer

  Access validation       Zod result/error        `serializer.errors`
  errors                                          

  Access validated data   Zod parsed result       `serializer.validated_data`

  Create/update database  Prisma / Mongoose       `serializer.save()`
  record                                          

  Represent model data    Often manual / ORM      `serializer.data`
  for response            output                  

  Send JSON response      `res.json(data)`        `Response(data)` plus DRF
                                                  renderer
  -----------------------------------------------------------------------------

### Does a serializer sanitize everything?

No. A serializer validates data types, required fields, constraints, and
custom rules. It does not automatically protect an application from
every form of malicious input.

Depending on the application, you may still need:

-   Input normalization and appropriate validation.
-   Context-appropriate output escaping.
-   Safe database query practices (Django ORM helps with parameterized
    queries).
-   Authentication and authorization.
-   File upload validation.
-   Protection against unsafe HTML or script content where relevant.

Do not treat validation as a replacement for all security controls.

## 11. Complete request and response flows

This is the most important part to understand.

There are two directions:

1.  Incoming request: frontend sends data to the backend.
2.  Outgoing response: backend sends data back to the frontend.

### A. Incoming flow --- creating a user

Suppose the React frontend sends:

``` javascript
await axios.post("/api/users/", {
  name: "Abdullah",
  email: "abdullah@gmail.com",
  age: 24
});
```

The request body contains JSON:

``` json
{
  "name": "Abdullah",
  "email": "abdullah@gmail.com",
  "age": 24
}
```

The steps are:

1.  **Frontend:** Sends an HTTP POST request containing JSON.
2.  **DRF parser:** Parses the JSON request body into Python-native
    data.
3.  **Django view:** Reads the parsed data through `request.data`.
4.  **Serializer:** Receives the data using
    `UserSerializer(data=request.data)`.
5.  **Validation:** `serializer.is_valid()` checks the incoming data.
6.  **Validated data:** `serializer.validated_data` contains the
    validated Python data.
7.  **Save:** `serializer.save()` creates the model instance.
8.  **Database:** Django ORM stores the record.
9.  **Response representation:** `serializer.data` provides the
    serialized representation.
10. **HTTP response:** `Response(serializer.data, status=201)` sends the
    response to the frontend.

Example view:

``` python
@api_view(['POST'])
def create_user(request):
    serializer = UserSerializer(data=request.data)

    if serializer.is_valid():
        serializer.save()
        return Response(
            serializer.data,
            status=status.HTTP_201_CREATED
        )

    return Response(
        serializer.errors,
        status=status.HTTP_400_BAD_REQUEST
    )
```

### B. Outgoing flow --- retrieving users

The frontend requests the users:

``` javascript
const response = await axios.get("/api/users/");
console.log(response.data);
```

The Django view retrieves the data:

``` python
users = User.objects.all()
```

This returns a Django QuerySet containing model instances. These are
Python objects, not JSON.

The serializer represents all of them:

``` python
serializer = UserSerializer(users, many=True)
```

Then:

``` python
serializer.data
```

produces Python-native, JSON-compatible data, such as:

``` python
[
    {
        'id': 1,
        'name': 'Abdullah',
        'email': 'abdullah@gmail.com',
        'age': 24
    }
]
```

The view returns:

``` python
return Response(serializer.data)
```

DRF's renderer converts the response data into JSON for the HTTP
response.

The React application receives the JSON through:

``` javascript
response.data
```

### Important distinction: there is no separate deserializer step for the response

The same serializer class can represent model instances as output and
validate incoming data as input. You do not normally create a separate
`Deserializer` class.

### Complete visual flow diagram

``` text
              INCOMING REQUEST
              =================

       React Frontend
              |
              | HTTP POST request (JSON)
              v
       Django REST Framework
              |
              v
          JSON Parser
       JSON -> Python data
              |
              v
         Django View
         request.data
              |
              v
        UserSerializer
              |
              v
      serializer.is_valid()
              |
        +-----+------+
        |            |
      Invalid       Valid
        |            |
        v            v
 serializer.errors  serializer.validated_data
        |            |
        v            v
   Error Response  serializer.save()
                     |
                     v
                  Database
                     |
                     v
               Created Model
                     |
                     v
              serializer.data
                     |
                     v
                Response()
                     |
                     v
              JSON Renderer
                     |
                     v
               React Frontend


              OUTGOING RESPONSE
              =================

               Database
                   |
                   v
          Django ORM QuerySet
                   |
                   v
           User Model Instances
                   |
                   v
             UserSerializer
             (many=True)
                   |
                   v
            serializer.data
          Python-native data
                   |
                   v
               Response()
                   |
                   v
             JSON Renderer
                   |
                   v
              HTTP Response
                   |
                   v
             React Frontend
```

### A simpler visual summary

**Incoming:**

``` text
JSON -> Parser -> request.data -> Serializer
     -> Validation -> validated_data -> save()
     -> Database
```

**Outgoing:**

``` text
Database -> Model Instance / QuerySet -> Serializer
         -> serializer.data -> JSON Renderer
         -> JSON Response -> Frontend
```

## 12. Important attributes and methods

  -----------------------------------------------------------------------
  Attribute / method                  Purpose
  ----------------------------------- -----------------------------------
  `request.data`                      Parsed incoming request data

  `serializer.is_valid()`             Runs serializer validation

  `serializer.errors`                 Provides validation errors

  `serializer.validated_data`         Provides validated Python data

  `serializer.save()`                 Creates or updates the model
                                      instance

  `serializer.instance`               The model instance associated with
                                      the serializer, when available

  `serializer.data`                   Provides the serialized
                                      representation

  `many=True`                         Indicates that the serializer is
                                      handling multiple objects

  `partial=True`                      Allows partial updates
  -----------------------------------------------------------------------

### Important usage order

For incoming data, the usual sequence is:

``` python
serializer = UserSerializer(data=request.data)

if serializer.is_valid():
    serializer.save()
    return Response(serializer.data)

return Response(serializer.errors, status=400)
```

Do not call `.save()` before successful validation.

## 13. Express-to-DRF cheat sheet

  Express.js / Node.js          Django REST Framework
  ----------------------------- -------------------------------------------
  `req.body`                    `request.data`
  `express.json()`              DRF JSON parser
  Zod / Joi                     Serializer validation
  `schema.safeParse()`          `serializer.is_valid()`
  Zod validation errors         `serializer.errors`
  Parsed/validated Zod result   `serializer.validated_data`
  `prisma.user.create()`        `serializer.save()` for a ModelSerializer
  `res.json(data)`              `Response(serializer.data)`
  Prisma / Mongoose model       Django Model
  Zod schema                    Serializer fields and validation

**Important:** This is a conceptual comparison, not a one-to-one
equivalence. Zod mainly validates and transforms data. DRF serializers
additionally provide model representation and, with `ModelSerializer`,
standard model creation and update behavior.

## 14. Common misunderstandings

### 1. Does the serializer parse raw JSON?

Not normally. DRF's parser handles the request body and exposes parsed
data through `request.data`. The serializer receives that data.

### 2. Is `serializer.data` the same as `serializer.validated_data`?

No.

-   `validated_data` is the validated input, available after successful
    validation.
-   `data` is the serialized representation intended for output.

### 3. Is a Python dictionary a JSON string?

No.

A Python dictionary is a native Python data structure. JSON is a data
format. DRF's renderer converts response data into JSON for
transmission.

### 4. Is there a separate deserializer class?

Usually not. DRF uses the serializer class for both input
validation/deserialization and output representation/serialization.

### 5. Does `serializer.save()` always create a new record?

No.

-   If the serializer was initialized without an existing instance,
    `.save()` normally calls `create()`.
-   If it was initialized with an existing instance, `.save()` normally
    calls `update()`.

### 6. What does `many=True` mean?

It tells the serializer to handle multiple objects, such as a QuerySet.

### 7. What does `partial=True` mean?

It allows a partial update without requiring every required field to be
included.

## 15. Quick revision

Remember these three important concepts:

  Code                          Remember it as
  ----------------------------- --------------------------------------------
  `request.data`                Parsed incoming request data
  `serializer.validated_data`   Validated data ready for saving
  `serializer.data`             Serialized data ready for the API response

### The two lines to memorize

**Incoming:**

``` text
JSON -> Parser -> Serializer -> Validation -> Database
```

**Outgoing:**

``` text
Database -> Serializer -> Python Data -> JSON Renderer -> Frontend
```

### Final takeaway

A Django REST Framework serializer is not merely a JSON converter. It is
a layer that validates incoming data and controls how Python objects are
represented in API responses. When using `ModelSerializer`, it also
provides convenient default logic for creating and updating Django model
instances.

Once you understand the incoming and outgoing directions, you understand
the fundamental purpose of Django REST Framework serializers.
