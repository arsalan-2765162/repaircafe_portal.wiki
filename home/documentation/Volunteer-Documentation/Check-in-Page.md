---
title: home/documentation/Volunteer-Documentation/Check-in Page
---
### Overview 
The Check-in Queue allows volunteers to manually accept or deny repair tickets submitted by visitors via the check-in form. It also allows volunteers to filter those repair tickets by category (Electrical Mains, Ceramics, etc.), and to change the category of the repair.

### Template Structure

Before any content is added to the page, the template for the check-in queue, titled `"waiting_list.html"`, does a few things:
- **Extends `"navbar.html"`**:  
    This allows the template to include the navigation bar, accessed via an icon positioned at the top left
    of the page.
- **`{% load static %}`**:  
  This allows the template to use the icons displayed on each ticket, as well as allowing styling on the
  page via external CSS, and the interactivity from JavaScript.
- **Adds a title in the title block**:  
  This changes the title in the tab to "Check-in Queue"

### Content Block

After adding a heading to the page and an error message if the check-in queue does not exist, the filter bar is added. 

#### Filter Bar

``` 
<div class="center-con">
        <form method="get" class="filter2">
            <p>{{ WaitingForm.itemCategory.label_tag }}
            {{ WaitingForm.itemCategory }}
            </p>
            <button type="submit">Apply Filter</button>
        </form>     
    </div>

```

In conjunction with the view code, this adds the filter bar seen above the queue. The following code, from the `waiting_list` view in `views.py`, applies the filter to the list of tickets to be displayed:

```
queue = Queue.objects.get(name="Waiting List")
        ticket_list = Ticket.objects.filter(queue=queue, repairStatus='WAITING_TO_JOIN').order_by('position')

        form = TicketFilterForm(request.GET or None)
        if form.is_valid():
            category_filter = form.cleaned_data.get('itemCategory')
            if category_filter and category_filter != 'ALL':
                ticket_list = ticket_list.filter(itemCategory=category_filter)
```  

This creates the list of tickets to be displayed by first retrieving the subset of tickets waiting to join the repair queue, and, if the filter category is not the default value ALL, filtering that subset.

#### Display Messages

Next, all messages that exist are displayed under the filter bar:

```
{% if messages %}
    <ul class="messages">
        {% for message in messages %}
            <li class="{{ message.tags }}">{{ message }}</li>
        {% endfor %}
    </ul>       
    {% endif %}
```
Messages are displayed if the volunteer accepts, denies or edits a ticket.

#### Adding Ticket Information

The next section of the page, on the condition that any tickets exist, displays all the tickets, displaying the basic information about them, and adding the appropriate images. An example of adding an image is seen below:
```
{% if ticket.get_itemCategory_display == "Electrical Mains" %}
                <img src="{% static 'images/plug_icon.png' %}" alt="plug icon">
```

Next, the ticket-specific information - item name, queue position and category - is displayed, along with a dropdown button:

```
<div class="ticket-header">
                <h2>Repair Request: {{ ticket.itemName }}</h2>
                <h2>Position: {{ ticket.position}}</h2>
                <h2>Category: {{ ticket.get_itemCategory_display}}</h2>
                <button class="dropdown-btn"><i data-feather="chevron-down"></i></button>
            </div>
```

The dropdown button reveals further information - visitor details and the issue with the item:

```
<div class="dropdown-content">
                
                <h2><div class="weak">Visitor Details:</div> <div class="inline">{{ ticket.customer }} </div></h2>
                <h2 class="item-description"><div class="weak">Issue: </div><div class="inline">{{ ticket.itemDescription }}</div></h2>
            </div>
```

#### Adding Volunteer Actions

After the information is added to the tickets, the buttons for volunteer actions (accept, deny, change category) are added. One button, for denying a repair ticket, is shown below. Note that these buttons only appear for volunteers.

```
{% if request.user.activerole == "volunteer" %}
                <div class="button-wrapper">
                    <form method="post" action="{% url 'RepairCafe:delete_ticket' ticket.repairNumber %}">     
                        {% csrf_token %}
                        <button class="btn btn-primary">
                            <i data-feather="x"></i>
                        </button>
                    </form>
                </div>
                {% endif %}
```

The functionality for accepting or rejecting tickets can be found in `views.py`, as `accept_ticket` and `delete_ticket` respectively.

#### JavaScript

At the bottom of the template the JavaScript for changing categories, and for closing modals when either clicking the cancel button or clicking outside of the pop-ups.