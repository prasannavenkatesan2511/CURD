# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 12\10\26
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
Experiment 03: Surface Area of a Right Cylinder
Python Code
```python
from django.shortcuts import render

def surfacearea(request):
    context = {}
    context['area'] = "0"
    context['r'] = "0"
    context['h'] = "0"
    
    if request.method == 'POST':
        r = request.POST.get('radius', '0') 
        h = request.POST.get('height', '0') 
        
        area = 2 * 3.14 * int(r) * int(h) + 2 * 3.14 * int(r) * int(r)
        context['area'] = area
        context['r'] = r
        context['h'] = h
    
    return render(request, 'mathapp/math.html', context)
```
### `urls.py`
```python
from django.contrib import admin
from django.urls import path
from mathapp import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('areaofsurface/', views.surfacearea, name="areaofsurface"),
    path('', views.surfacearea, name="areaofsurfaceroot"),
]
```

## HTML Code (`math.html`)
```html

<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Area of Surface</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <style>
        body {
            background-color: #00ff11;
        }

        .edge {
            width: 100%;
            padding-top: 150px;
            text-align: center;
        }

        .box {
            display: inline-block;
            border: thick dashed white;
            width: 500px;
            min-height: 300px;
            font-size: 20px;
            background-color: rgb(23, 53, 222);
        }

        .formelt {
            color: black;
            text-align: center;
            margin-top: 7px;
            margin-bottom: 6px;
        }

        h1 {
            color: rgb(227, 176, 11);
            padding-top: 20px;
        }
    </style>
</head>

<body>

<div class="edge">
    <div class="box">

        <h1>Surface area of a Right Cylinder</h1>

        <form method="POST">
            {% csrf_token %}

            <div class="formelt">
                Radius:
                <input type="text" name="radius" value="{{r}}"> m
            </div>

            <div class="formelt">
                Height:
                <input type="text" name="height" value="{{h}}"> m
            </div>

            <div class="formelt">
                <input type="submit" value="Calculate">
            </div>

            <div class="formelt">
                Area:
                <input type="text" name="area" value="{{area}}"> m<sup>2</sup>
            </div>

        </form>

    </div>
</div>

</body>
</html>
```

## OUTPUT
<img width="1760" height="894" alt="2bf27c5a-a5b7-489c-a9eb-b2ca415cab73" src="https://github.com/user-attachments/assets/c2dc3d8f-f981-4e49-a2ef-02471d05ff2c" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


