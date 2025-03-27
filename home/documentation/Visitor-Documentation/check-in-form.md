---
title: Check-in Form
---

### Overview
The check-in form is where visitors enter their details and that of their item to be repaired after they log in.

#### Template Structure

Before any content is added, the template does a few things:

- extend `base.html`:
  Unlike the volunteer and repairer pages, visitor pages do not inherit `navbar.html`, as they aren't
  allowed to navigate beyond the linear visitor flow.

- load static files:
  Like most other pages, `checkin_form.html` must use JavaScript, which is a static file. Furthermore, the
  form uses a combination of external CSS from the static files and Bootstrap CSS, loaded below.

- load Bootstrap CSS file:
  Bootstrap is used in the check-in form to provide consistent and conventional styling in a mobile-
  friendly and convenient way.

- add title:
  Like other pages, `checkin_form.html` needs a title for the tab.

#### Form Content

Firstly, the form and background are styled using CSS, and the title is added:
```
<div class="back-ground1">
    <div class="checkout-form checkin">
        <h1>Checkin Form <i data-feather="clipboard"></i></h1>
```

The code below then:
- Defines a form with method="post", used to process the data entered

- Inserts a CSRF token as a security measure

- Checks for errors after form submission. Asks the visitor to correct the errors until they submit a valid 
  form

- Loads the form with each field in paragraphs. The complete form can be found in `forms.py` as 
  `CheckinForm`.


```
<form method="post">
                {% csrf_token %}
                {% if form.errors %}
                <div class="alert alert-danger">
                    Please correct the errors below.
                </div>
                {% endif %}
                {{ form.as_p }}
                <button class="btn-primary" type="submit">Submit</button>
                <button class="btn-primary demo" type="button" id="demo-autofill2">Demo Autofill</button>
            </form>
```

Finally, the JavaScript is loaded:

```
<script src="{% static 'js/autofillCheckin.js' %}" defer></script>
```