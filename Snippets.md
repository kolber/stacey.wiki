Put your snippets here.
<hr>
# Recursive menu
<hr>
By @mjau-mjau

Just wanted to share a snippet for creating a recursive menu in Stacey 3.* with Twig. Simply create a partial template partials/root-menu.html:

    {% for child in node|default(page.root) %}
    <li{% if child.children_count > 0 %} class=has-dropdown{% endif %}>
      <a href="/{{ child.permalink }}">{{ child.label|default(child.slug|title) }}</a>
      {% if child.children_count > 0 %}
      <ul class=dropdown>
        {% include "partials/root-menu.html" with {'node': child.children} %}
      </ul>
      {% endif %}
    </li>
    {% endfor %}

In the above, you may need to edit the content of the `<a>` link.

Add it to your main template like this:

    <ul class="your-menu-class">
      {% include 'partials/root-menu.html' %}
    </ul>
<hr>
<hr>
