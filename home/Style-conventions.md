### Style Convention Document for Repair Cafe Django Project

This style guide outlines conventions for consistent and readable code in our Django project. It will cover Python, HTML templates, JavaScript, and CSS.

---

#### **Python (Back-end Code)**

* **Naming Conventions**:
  * Functions and variables: `snake_case`
  * Classes: `PascalCase`
  * Constants: `ALL_CAPS`
* **File Organization**:
  * Group imports logically: standard library, third-party libraries, and Django imports, followed by project-specific imports.
  * Use two blank lines between top-level functions and classes.
  * Use one blank line between methods in a class.
* **Commenting**:
  * Docstrings for all public methods and classes.
  * Use `#` for inline comments.

#### **HTML (Templates)**

* **Tag Formatting**:
  * Use lowercase for HTML tags and attributes.
  * Indent nested elements by 1 tab.
  * Close all self-closing tags (e.g., `<img />`).
* **Block Tags**:
  * `{% block %}` and `{% endblock %}` should be indented and aligned properly.
* **Class Naming**:
  * Use `kebab-case` for CSS class names.