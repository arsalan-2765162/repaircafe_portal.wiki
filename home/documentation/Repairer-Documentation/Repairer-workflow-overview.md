# **Repairer Workflow**

- **Views**:
  - Location: `RepairCafe/RepairCafe/views.py`
  - Contains the views that handle the logic for repairer-related actions.
- **Templates**:
  - Location: `RepairCafe/templates/RepairCafe`
  - Contains the HTML templates for the repairer pages.

## 1. **Enter Password**

- **View**: `enter_password`
- **Template**: `enter_password.html`
- Repairers must first enter the repairer password on the Enter Password page.

## 2. **Login**

- **View**: `repairer_login`
- **Template**: `repairer_login.html`

After entering the password, repairers can select one of the repairer profiles to log in as. Each repairer profile has a name and image, by default there exists a guest repairer that repairers can also log in as. 

The following code displays each repairer

```html
<div class="repairers">
    {% for r in repairers %}
        <button class="repair-prof" onclick="selectRepairer(this, '{{ r.name }}')" type="button">
            <div class="repair-prof-content">
                <h2>{{ r.name }}</h2>
                {% if r.picture %}
                    <img src="{{ r.picture.url }}" alt="{{ r.name }}'s picture" style="width: 200px; height: auto;">
                {% else %}
                    <img src="{% static 'images/default.jpg' %}" alt="{{ r.name }}'s picture" style="width: 200px; height: auto;">
                {% endif %}
            </div>
        </button>
    {% empty %}
        <p>No repairers available.</p>
    {% endfor %}
</div>
```

## 3. **View Repair Queue**

- **View**: `main_queue`
- **Template**: `main_queue.html`

Once logged in, repairers will be directed to the **Repairer Queue** where they can view all items to be repaired.

Documentation for the Repair Queue can be found here: [Repair Queue page](home/documentation/Repairer-Documentation/Repair Queue page)

## 4. **Filter Items**

- At the top of the page, there’s a **filter** to organize items by:
  - **Repair status**
  - **Item category**
- **Colour-coded items**:
  - Items that have been waiting for more than 30 minutes: Bright red
  - Items that have been waiting for more than 15 minutes: Slightly reddish-orange
  - Items that have been waiting for less than 15 minutes: Orange
- To view items that need PAT testing, use the "Needs PAT tested" filter.

## 5. **Accept Repair Item**

- To repair an item, click on the **"Accept Repair"** button for the item in the queue.
- The visitor will be notified with a prompt that includes:
  - Your name
  - Your photo
  - A message to meet you.

## 6. **Complete or Incomplete Item**

- **View**: `repair_item`
- **Template**: `repair_item.html`
- After repairing, mark the item as:
  - Complete, or
  - Incomplete with a reason for incompletion.

## 7. **Provide Feedback**

- **View**: `ticket_feedback`
- **Template**: `ticket_feedback.html`
- Once the item is marked as complete or incomplete, the repairer will be prompted to **provide feedback** on the ticket.

## 8. **Redirect to Repair Queue**

- After feedback is given, the repairer will be redirected back to the **Repair Queue**.

## 9. **Logout**

- **View**: `logout`
- **Template**: `logout.html`
- To log out, navigate to the **Logout page** via the **sidebar**.