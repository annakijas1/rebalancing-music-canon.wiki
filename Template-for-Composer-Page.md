Template files are located in the [repository in this folder](https://github.com/annakijas1/rebalancing-music-canon/tree/main/_templates)

At the top of each composer page you need to include these five elements. You will only need to add info about the composer in these elements: title, century, and permalink.  

---
    layout: page
    title: Last Name, First Name (Dates)
    category: incipits
    century: number
    permalink: /lastname/
---

Provide a link to the composer's wikipedia or professional page (if one exists). If there is a public domain image in Wikipedia, click on the image and then more details to view the file. Go to "use this file on the web" to view the embed code and then insert the full embed code below the five elements. Here is an example of a [composer page](https://github.com/annakijas1/rebalancing-music-canon/blob/main/_texts/agnesi.md).

Insert the wikipedia link below in the two spots as identified:

*Learn more about this composer at <a href="insert link to wikipedia or composer website" target="_blank">insert the same link as before</a>*
<br/>

### Works with Incipits
<ul class="texts">
    {% for item in site.texts %}
    //Type in the last name and first name of the composer, as above//
      {% if item.author == "Last Name, First Name" %}
          <li class="text-title">
          <a href="{{ site.baseurl }}{{ item.url }}">
        {{ item.title }}
              </a>
    </li>
      {% endif %}
    {% endfor %}
</ul>