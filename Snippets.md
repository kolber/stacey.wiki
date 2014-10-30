Put your snippets here.
<hr>
## Menu active class without javascript
By @o-l-e

Found a way of adding active class to menu items even when at a lower children level using the is_current variable in Stacey 3. Note that i am not rendering the sub levels as lists, only adding an "active" class to the top level menu link (Projects), even if in a deeper level within "Projects". Adding the active class partial to lower levels will also work. 

To explain:
If you are inside "/projects", it will add active class to Projects. If you are in "/projects/project-1/" or at a lower level, it will add active class to Projects (unless you add the active-class.html to a lower level).

Example markup for the menu:

	<div id="menu">
	    {% for child in page.root %}
	    <ol>
	        <li><a{% include "partials/navigation/active-class.html" %} href="{{child.url}}">{{child.title}}</a></li>
	    </ol>
	    {% endfor %}
	</div>

Then create a partial as referenced in the link tag above named 'partials/navigation/active-class.html' (this partial works similar to the children.html looped partial:

	{% if child.is_current %} class="active"{% endif %}{% for child in child.children %}{% include 'partials/navigation/active-class.html' with { 'page' : child } %}{% endfor %}

Now style the active class in your CSS and jump with joy:

	#menu .active { font-style: italic; }

<hr>
## Recursive menu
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