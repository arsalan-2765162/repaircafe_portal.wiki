## **Overview**

The Repair Queue allows repairers to view and manage repair tickets submitted by visitors. Repairers can:

* Filter repair tickets by category (e.g., Electrical Mains, Ceramics, etc.).
* View ticket details such as item name, queue position, repair status, and description.
* Accept repairs redirecting them the the repair item page and prompting the visitor to meet the repairer.
* PAT test items, accepting or rejecting the PAT test for said item.

---

## **Template Structure**

Before any content is displayed on the page, the template for the repair queue, titled `"main_queue.html"`, does the following:

* **Extends `"navbar.html"`**\
  This ensures the page includes the navigation sidebar, which is accessible via an icon positioned at the top left of the page.
* **Loads static files**

  `{% load static %}`

  This allows the template to use external CSS for styling, JavaScript for interactivity, and icons for UI elements.
* **Sets the page title**

  `{% block title %}Repair Queue{% endblock %}`

  This updates the browser tab title to `"Repair Queue"`.

---

## **View: `main_queue`**

**Location:** `RepairCafe/views.py`

The `main_queue` view retrieves and filters repair tickets, then passes them to the template.

### **Retrieving Repair Tickets**

The view fetches all tickets from the main queue, ensuring only those with the `"WAITING"` status are displayed by default.

```python
queue = Queue.objects.get(name="Main Queue")
        ticket_list = Ticket.objects.filter(queue=queue).order_by('position')
```

### **Applying Filters**

The repair queue allows repairers to filter tickets based on status and item category, by default it is the `WAITING` status

```python
        #retrive filter paremeters for queue
        form = TicketFilterForm(request.GET or None)
        if form.is_valid():
            status_filter = form.cleaned_data.get('repairStatus') or 'WAITING'
            category_filter = form.cleaned_data.get('itemCategory')
            if status_filter and status_filter != 'ALL':
                ticket_list = ticket_list.filter(repairStatus=status_filter)
            if category_filter and category_filter != 'ALL':
                ticket_list = ticket_list.filter(itemCategory=category_filter)
        else:
            ticket_list = ticket_list.filter(repairStatus='WAITING')
```

Example:

* If a repairer selects `"Electrical Mains"` as the category, the list updates to show only electrical mains repair tickets.
* If `"Needs PAT tested"` is selected as the repair status, only repairs that currently need PAT tested are shown.

### **Age Calculation for Ticket Priority**

To highlight older tickets, the system calculates the ticket's age in minutes.

```python
        for ticket in ticket_list:
            ticket.age_minutes = (timezone.now() - ticket.time_created).total_seconds() / 60
```

Example:

* A ticket created 20 minutes ago will have `ticket.age_minutes = 20`.

---

## **Template: `main_queue.html`**

**Location:** `RepairCafe/templates/RepairCafe/main_queue.html`

### **Filter Bar**

The filter bar allows repairers to refine the list of displayed tickets.

```html
    <div class = "center-con">
        <form method="get" class="filter">
                {{ FilterForm.as_p }}
                <button type="submit">Apply Filter</button>
        </form>
    </div>
```

Example:

* If a repairer selects `"Ceramics"` and `"Currently being repaired"`, only clothing repairs currently being worked on will be shown.

### **Displaying Repair Tickets**

Each ticket is displayed with relevant details:

The ticket header is displayed using the following code:

```html
<div class="ticket-info" >
                    <div class="ticket-header">
                        <h2>Repair #{{ ticket.repairNumber }}: {{ ticket.itemName }}</h2>
                        <h2>Position:  {{ ticket.position }}</h2>
                        <h2>Category: {{ ticket.get_itemCategory_display }}</h2>
                        <button class="dropdown-btn"><i data-feather="chevron-down"></i></button>
                    </div>
```

Example:

* A ticket with `"Laptop"` as the item name and `"3"` as its queue position will display:

  `Repair Request: Laptop`

  `Position: 3`

  `Category: Electrical Mains`

### **Ticket Priority Colour Coding**

Tickets change colour based on their waiting time:

```html
            <div class="ticket-form {% if ticket.age_minutes <= 15 %}new-ticket
                                    {% elif ticket.age_minutes <= 30%}mid-ticket
                                    {% else%}old-ticket{% endif %}" 
                data-repair-number="{{ ticket.repairNumber }}">
```

Example:

* A repair ticket waiting for **10 minutes** → **Orange background**
* A repair ticket waiting for **15 minutes** → **Reddish-orange**
* A repair ticket waiting for **30+ minutes** → **Bright red**

### **Dropdown for Additional Ticket Details**

Clicking the dropdown button reveals more ticket information:

```html
<div class="dropdown-content">
                        <h2><div class ="weak">Visitor Details:</div><div class="inline">{{ ticket.customer }}</div></h2>
                        <h2><div class ="weak">Repair Status:</div><div class="inline">{{ ticket.get_repairStatus_display }}</div></h2>
                        {% if ticket.repairStatus == "INCOMPLETE" %}
                            <h2><div class ="weak">Incomplete Reason:</div><div class="inline">{{ ticket.get_incompleteReason_display }}</div></h2>
                        {% endif %}
                        <h2 class="item-description"><div class ="weak">Repair Description:</div> <div class="inline">{{ ticket.itemDescription}}</div></h2>
                    </div>
                </div>
```

Example:

* A tickets dropdown may display:

  `Visitor Details: John Doe`

  `Repair Status: Wating`

  `Repair Description: Screen flickering on laptop`

---

## **Repairer Actions**

Repairers can accept repair tickets or mark them as needing a PAT test.

### **Accepting a Repair**

* A repairer can take ownership of a repair by clicking the "Accept Repair" button
* After clicking the button a modal pop up will open
* If they click the accept the repair button on the modal pop up, they will be redirected to the repair_item page for the respective tickets repair number

```html
{% if ticket.repairStatus == "WAITING" %}
                {%if request.user.activerole == "repairer" %}
                <button 
                    type="button" 
                    class="btn btn-primary" 
                    onclick="openModal('{% url 'RepairCafe:repair_ticket' ticket.repairNumber %}', 
                    '{{ ticket.itemName }}', '{{ ticket.get_itemCategory_display }}', 
                    '{{ ticket.repairNumber }}')"
                    >
                        Accept Repair
                    </button>
                    {% endif %}
                {% endif %}
```

Example:

* When Repairer Bob clicks `"Accept Repair"` on a laptop ticket with repair number 21, its repair status updates from `"WAITING"` to `"BEING_REPAIRED"` and Bob will be redirected to the repair_item page url: `RepairCafe/repair_item/21` to repair the item.

### **PAT Testing items**

If an item requires a PAT test , a repairer can PAT test it:

* When the PAT test button is clicked a PAT testing modal pop up will open
* From this modal pop up repairers can either **accept** or **reject** the PAT test
* Once they have accepted/rejected the item for PAT testing it will be moved on to the checkout queue

```html
                {% if ticket.repairStatus == "NEED_PAT" %}
                {%if request.user.activerole == "repairer" %}
                    <button 
                        type="button" 
                        class="btn btn-primary" 
                        onclick="openPatModal('{% url 'RepairCafe:pat_test' repairNumber=ticket.repairNumber %}', 
                        '{{ ticket.itemName }}', '{{ ticket.get_itemCategory_display }}', 
                        '{{ ticket.repairNumber }}',
                        'accept')"

                    >
                        PAT Test
                    </button>
                    {% endif %}
                {% endif %}
```

Example:

* A repairer clicks PAT test on a **kettle** that needs PAT testing before checking out.

### **Accept Repair Modal pop-up**

* The accept repair modal opens when the accept repair button is clicked
* It displays the items repair number, item name and category
* It contains two buttons an accept button and a Back button 
  * The accept button calls the repair_ticket function on the visitors ticket and redirects the repairer to the repair_item view for the respective ticket 
  * The back button closes the modal

```html
    <!-- Modal -->
    <div id="confirmationModal" class="modal">
        <div class="modal-content">
            <span class="close">&times;</span>
            <h1 id="modal-title">Accept Repair?</h1>
            <p id="modal-item-details"></p>
            <div class="buttons">
                <button class="btn btn-reject cancel-btn">Back</button>
                <form id="accept-form" action="" method="post">
                    {% csrf_token %}
                    <button type="submit" class="btn btn-accept" id="modal-submit-button">Accept</button>
                </form>
            </div>
        </div>
    </div>
```

### **PAT Testing Modal pop-up**

* The PAT test modal opens when a repairer clicks on a tickets PAT test button
* It displays 
  * the tickets repair number, name and category
  * An accept, reject and back button 
* If the accept or reject modal buttons are clicked, the `pat_test` function in views.py is called on the ticket, marking it accepted or rejected respectively and sending it to the checkout queue.

```html
    <!-- PAT Test Modal -->
    <div id="patTestModal" class="modal">
        <div class="modal-content">
            <span class="close">&times;</span>
            <h1>Confirm PAT Test?</h1>
            <p id="pat-modal-item-details"></p>
            <div class="buttons">
                <button class="btn btn-reject cancel-btn">Back</button>
                <form id="reject-pat-form" action="" method="post">
                    {% csrf_token %}
                    <input type="hidden" name="action" value="reject">
                    <button type="submit" class="btn btn-reject">Reject PAT</button>
                </form>
                <form id="pat-test-form" action="" method="post">
                    {% csrf_token %}
                    <input type="hidden" name="action" value="accept">
                    <button type="submit" class="btn btn-accept">Approve PAT</button>
                </form>
            </div>
        </div>
    </div>
```

---

## **JavaScript Files**

| **File** | **Function** |
|----------|--------------|
| `static/js/main_queue_modal.js` | Handles modals for accepting repairs and PAT test confirmation. |
| `static/js/navbar.js` | Manages sidebar navigation. |
| `static/js/dropdown.js` | Handles dropdown functionality for viewing ticket details. |

---

## **URL Configuration**

`urls.py` includes the following mapping/path for the repair queue:

```python
path('main_queue', views.main_queue, name='main_queue'),
```