

## Dashboard Template for TicketStatsModule

### Overview
This template extends the default Django admin tools dashboard module template and includes custom functionality for filtering and visualizing ticket data based on user-selected parameters. It utilizes JavaScript along with Django template tags to enhance user interaction and data presentation.

### Template Details

- **Template Extension**: Inherits structures from `admin_tools/dashboard/module.html` to maintain consistency with other admin modules.
- **Localizations**: Uses the `{% load i18n %}` tag to enable translation of text, making the module accessible in different languages.

### HTML Structure

#### Date and Category Filters
Provides form inputs for users to filter ticket data by date and category. Includes:
- **Date Filters**: Input fields for starting and ending dates, allowing users to define the date range.
- **Category Filter**: A dropdown to select ticket categories, with an option to view all categories.

```html
<form method="get" id="statusFilterForm">
    <label for="status_start_date">{% trans "Dates after" %}:</label>
    <input type="datetime-local" id="status_start_date" name="status_start_date" value="{{ request.GET.status_start_date }}">
    <br>
    
    <label for="status_end_date">{% trans "Dates before" %}:</label>
    <input type="datetime-local" id="status_end_date" name="status_end_date" value="{{ request.GET.status_end_date }}">
    <br>

    <label for="repair_category">{% trans "Repair Category" %}:</label>
    <select id="status_repair_category" name="status_repair_category">
        <option value="">All categories</option>
        {% for category in module.children.categories %}
            <option value="{{category}}" {% if request.GET.status_repair_category == category %}selected{% endif %}>{{category}}</option>
        {% endfor %}
    </select>
    <br>

    <button type="submit">{% trans "Filter" %}</button>
    <!-- Reset Button -->
    <button type="button" onclick="clearStatusData()">{% trans "Reset" %}</button>
</form>
```

#### JavaScript Interaction
- **Form Submission Handling**: Custom JavaScript handles the form submission to preserve existing query parameters and apply new filter settings without reloading the page unnecessarily.
- **Chart Initialization**: Uses Chart.js to display a bar chart based on the filtered data, which updates dynamically as filters are applied.

### JavaScript Code Explanation

1. **Form Submission Override**: Prevents the default form submission and updates the URL parameters based on the selected filters, then redirects to the updated URL.
2. **Data Clearing Functionality**: Provides a mechanism to clear all selected filters and refresh the page to show unfiltered data.
3. **Chart Rendering**: Initializes a bar chart displaying the number of tickets per status, configured to start the y-axis at zero for clarity.

```javascript
document.getElementById('statusFilterForm').onsubmit = function(event) {
    event.preventDefault(); // Prevent default form submission
    // URL manipulation to include filter parameters
    // Redirection to the updated URL
}

function clearStatusData() {
    // Clear fields and redirect
}

document.addEventListener('DOMContentLoaded', function() {
    // Chart.js initialization and configuration
});
```

### Styling
- **Horizontal Rule**: A styled horizontal rule is used to visually separate the filter form from the chart display.

```html
<hr style="height: 10px; background-color: grey; border: none;">
```

### Visualization
- **Canvas Element for Chart**: The template includes a canvas element where the Chart.js bar chart is rendered, displaying the filtered ticket data visually.
- **Dynamic Data Injection**: Uses Django template loops to inject data into the Chart.js configuration, ensuring that the chart reflects the current state of the filters.

```html
<canvas id="simpleBarChart" width="400" height="400"></canvas>
```

