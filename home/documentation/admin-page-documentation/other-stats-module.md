---
title: 'other stats module template '
---

## Template Documentation: Other Statistics Dashboard Module

### Overview
This Django template is part of the RepairCafe project's admin dashboard. It facilitates dynamic filtering and visualization of various statistics such as visitor check-ins, check-outs, and repair outcomes, enhancing the admin's ability to monitor operational metrics over specified date ranges.

### Template Structure

#### Base Template Extension
- **Extends**:
  - Inherits from `"admin_tools/dashboard/module.html"` to maintain consistent styling and functionality with other admin dashboard modules.

#### Localization Support
- **Localization**:
  - Utilizes `{% load i18n %}` to support translations, enabling the display of content in the admin's preferred language.

### Content Block

#### Form for Date Filtering
- **Form Setup**:
  - A form to allow users to filter statistics by specific date ranges. It includes inputs for start and end dates and buttons for submission and resetting the filters.

```html
<form method="get" id="otherStatsFilterForm">
    <label for="other_stats_start_date">{% trans "Dates after" %}:</label>
    <input type="datetime-local" id="other_stats_start_date" name="other_stats_start_date" value="{{ request.GET.other_stats_start_date }}">
    <br>
    <label for="other_stats_end_date">{% trans "Dates before" %}:</label>
    <input type="datetime-local" id="other_stats_end_date" name="other_stats_end_date" value="{{ request.GET.other_stats_end_date }}">
    <br>
    <button type="submit">{% trans "Filter" %}</button>
    <button type="button" onclick="clearOtherStatsDates()">{% trans "Reset" %}</button>
</form>
```

#### JavaScript for Dynamic Interaction
- **Form Submission Handling**:
  - JavaScript manages form submissions to dynamically update the URL with the selected date filters without reloading the page. It also includes functions to clear the selected dates and reset the view.

```javascript
document.getElementById('otherStatsFilterForm').onsubmit = function(event) {
    // Handle form submission
};

function clearOtherStatsDates() {
    // Clear dates and reset URL parameters
};
```

#### Display of Statistics
- **Statistics Display**:
  - The template dynamically displays various statistics like the number of visitors checked in and out, and the number of successful and unsuccessful repairs. Each statistic is contained in a separate `<div>` for clarity.

```html
<div class="statsdiv"><h2> Visitors Checked In: <br><h3 class="statnumber">{{ module.children.checkedin }}</h3></h2><br></div>
<div class="statsdiv"><h2>Visitors Checked Out: <br><h3 class="statnumber">{{ module.children.checkedout }}</h3></h2><br></div>
<div class="statsdiv"><h2>Successful Repairs: <br><h3 class="statnumber">{{ module.children.successful }}</h3></h2><br></div>
<div class="statsdiv"><h2>Unsuccessful Repairs: <br><h3 class="statnumber">{{ module.children.unsuccessful }}</h3></h2><br></div>
```

- **Dynamic Category Percentage Display**:
  - Iterates over a dictionary containing percentages of items by category to display them dynamically, providing insights into the distribution of item types handled.

```html
{% for cat, per in module.children.catpercentages.items %}
<div class="statsdiv"><h2>Percentage of {{ cat.1 }} items: <br><h3 class="statnumber">{{ per }}</h3></h2><br></div>
{% endfor %}
```

### Styling and Layout
- **Styling**:
  - Includes minimal inline styling for the horizontal rule to visually separate form inputs from statistical data, enhancing readability.

### Example Block Use
This template is specifically designed for use within a Django admin dashboard module that requires dynamic data filtering and detailed visualization of operational statistics. It supports decision-making by providing immediate insights into various aspects of the operational performance of the RepairCafe.

