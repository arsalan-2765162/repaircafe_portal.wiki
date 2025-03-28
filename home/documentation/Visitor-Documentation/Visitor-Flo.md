---
title: Visitor Flow
---
# **Visitor Flow Documentation**

- **Views**:
  - Location: `RepairCafe/RepairCafe/views.py`
  - Contains the views that handle the logic for visitor-related actions.
- **Templates**:
  - Location: `RepairCafe/templates/RepairCafe`
  - Contains the HTML templates for the visitor pages.

## **House Rules**

* View: `house_rules`
* Template: `house_rules.html`

This page is the first page the visitor is redirected to after entering the visitor password on the enter password page. It presents visitors with the house rules and requires them to check a box agreeing to them to continue to the next page.

## **Check-in Form**

* View: `checkin_form`
* Template: `checkin_form.html`

Please view documentation for check-in form at [Check-in Form](home/documentation/Visitor-Documentation/check-in-form)

## **Wait for accept**

* View: `wait_for_accept`
* Template: `wait_for_accept.html`

This page is where visitors are redirected to after submitting the check in form. It presents their repair number and a thank you message for their request. When visitors have reached this page their ticket will appear in the volunteers check-in queue. If their ticket is accepted they will be redirected to the wait for repair page.

## **Wait for repair**

* View: `wait_for_repair`
* Template: `wait_for_repair.html`

After visitors have been accepted from the check-in queue by a volunteer their ticket will be added to the repair queue and they will be redirected to the wait_for_repair page.

Their repair number and current position on the page is displayed.

```html
    <div class="row2">
        <div class = "numberSquare">
            <h3>Your Repair Number</h3>
            <p>
            #{{ ticket.repairNumber }}
            </p>
        </div>  
        <div class = "numberSquare">
            <h3>Position In Queue</h3>
            <p id="position">
            {{ ticket.position }}
            </p>
        </div> 
    </div>
```

The following script connects to a web hook and updates the visitors position in the queue in real time.

```html
<script>
    const protocol2 = window.location.protocol === "https:" ? "wss://" : "ws://";
    const socket = new WebSocket(`${protocol2}${window.location.host}/ws/ticket_status/${repairNumber}/`);

    socket.onmessage = function(e) {
        const data = JSON.parse(e.data);
        updatePosition();
    };

    function updatePosition() {
        const repairNumber = "{{ ticket.repairNumber }}";  
       
        fetch(`/RepairCafe/queue_position/${repairNumber}/`)
            .then(response => response.json())
            .then(data => {
                if (data.position) {
                    document.getElementById('position').textContent = data.position;
                }
            })
            .catch(error => console.error('Error fetching position:', error));
    }
</script>
```

The following script plays a chime sound and a vibration (if possible) when users first reach this page

```html
<script>
    window.onload = function() {
        const chime = document.getElementById('chime');
        chime.play();
        
        if ("vibrate" in navigator) {
            navigator.vibrate(200) 
        }
    };
</script>
```

## **Repair prompt**

* View: `repair_prompt`
* Template: `repair_prompt.html`

Once visitors item/ticket has been accepted by a repairer they will be redirected to the repairer prompt page.

The repairers photo and name is displayed to the visitor in the following code

```html
<div class="repairbg">
    <h1>We are ready to see you</h1>
    <h2 id="status-message">Please make your way to {{ repairer.name }}</h2>
    {% if ticket.repairer.picture %}
        <img src="{{ ticket.repairer.picture.url }}" alt="{{ ticket.repairer.name }}'s picture"  class="repairer-prompt-img">
    {% endif %}
    <div class = "numberSquare">
        <h3>Your Repair Number</h3>
        <p>
        #{{ ticket.repairNumber }}
    </p>
    </div>  
```

The following script plays a chime sound and a vibration (if possible) when visitors reach this page.

```html
<script>
    window.onload = function() {
        const chime = document.getElementById('chime');
        chime.play();
        
        if ("vibrate" in navigator) {
            navigator.vibrate(200) 
        }
    };
</script>
```

## **Wait for PAT**

* View: `wait_for_pat`
* Template: `wait_for_pat.html`

If a visitors item has the item category "Electrical Mains" they will be redirected to the wait for PAT page.

This page notifies them that their item needs PAT testing and prompts them to make their way to the PAT testing desk

```html
<div class="repairbg">
    <h1>Your item needs PAT testing</h1>
    <h2 id="status-message">Please make your way to the PAT Testing Desk</h2>
    <div class = "numberSquare">
        <h3>Your Repair Number</h3>
        <p>
        #{{ ticket.repairNumber }}
    </p>
    </div>  
    <a id="next-page" style="display:none;" href="{% url 'RepairCafe:wait_for_checkout' ticket.repairNumber %}"><h1>Next Page</h1></a>
</div>
```

## **Wait for checkout**

* View: `wait_for_checkout`
* Template: `wait_for_checkout.html`

After visitors item has been repaired they (and PAT tested if needed) they will be redirected to the wait for checkout page. Their item will now be present in the checkout queue for a volunteer to checkout.

Visitors are presented with their repair number and are prompted to bring their item to the checkout queue.

```html
<div class="purp-bg purple">
    <h1>Your repair is now complete </h1>
    <h3 id="status-message">Please bring your item to the check out desk</h3>
    <div class = "numberSquare">
        <h3>Your Repair Number</h3>
        <p>
        #{{ ticket.repairNumber }}
    </p>
    </div>  
    <a id="next-page" style="display:none;" href="{% url 'RepairCafe:checkout' ticket.repairNumber %}"><h1>Next Page</h1></a>
</div>
```

## **Checkout**

* View: `checkout`
* Template: `checkout.html`

Once the visitors item has been checked out of the check out queue they will be presented a checkout form to fill out.

The form presented can be found in `forms.py` as `CheckoutForm`

```html
<div class="back-ground1">
    <div class="checkout-form ">
        <h1>Checkout Form <i data-feather="clipboard"></i></h1>
        <div class="form-group">
            <form method="post">
                {% csrf_token %}
                {% if form.errors %}
                <div class="alert alert-danger">
                    Please correct the errors below.
                </div>
                {% endif %}
                {{ form.as_p }}
                <button class="btn-primary" type="submit">Submit</button>
                
            </form>
        </div>
    </div>
</div>
```

## **Checkout success**

* View: `checkout_success`
* Template: `checkout_success.html`

Once visitors have submitted the checkout form they will be presented with the checkout success page.

A thank you message is shown and a link to the Repair Cafe website

```html
<div class="purp-bg purple">
    <h1>You’re All Set!</h1>
    <h1>Thank you for attending the Repair Café</h1>
    <h3>Your support makes a difference. If you’re happy with our service, 
        please spread the word about the Repair Café!</h3>
    <h3>
        <a href="https://repaircafeglasgow.org/upcoming-events/">Click Here to see info on our upcoming events</a>
    </h3>
</div>
```