## Use this skin

In `_config.yml`, set `skin` inside your existing `chulapa-skin` section. Keep
any other settings, including your `vars` overrides:

```yaml
chulapa-skin:
  skin: {{ page.skin }}
```

Restart your local preview after changing `_config.yml`.

## Customize and check

Your existing `vars` overrides still apply. Autothemer fills undefined colors 
only. See the color guide for more appearance settings.

Check text, links, buttons and keyboard focus against the actual backgrounds on
your site, including hover, active and disabled states. A skin preview does not
guarantee accessible contrast for every component or your custom colors.

{%- assign: current_skin = page.skin %}

{% assign alldocs = site.documents | where_exp: "item", "item.collection == 'skins'" | sort: "skin" %}

{% assign valid_skin = '' | split: ',' %}
{% for post in alldocs %}
   {% if post.skin %}
    {% assign doc = alldocs | where_exp: "item", "item.id == post.id" %}
    {% assign valid_skin = valid_skin | concat: doc %}
   {% endif %}
{% endfor %}

<h2 id="skin-selector">Select a skin</h2>
<p>This form is sticky, use it to quickly switch between skins.</p>

<div class="sticky-top my-7" style="top:70px;">
  <div class="row">
    <form class="theme-info theme-subtle theme-border p-4 rounded-5">
      <div class="row align-items-center">
        <div class="col-auto">
          <label for="skin-preview" class="col-form-label-sm">Skin preview</label>
        </div>
        <div class="col-auto flex-fill">
          <select class="form-control form-control-sm" id="skin-preview">
        {% for post in valid_skin %}
          {% if current_skin == post.skin %}
          <option selected>{{- post.skin -}}</option>
          {% else %}
          <option value="{{- post.url | absolute_url | append: '#use-this-skin' -}}">{{- post.skin -}}</option>
          {% endif %}
        {% endfor %}
          </select>
        </div>
      </div>
    </form>
  </div>
</div>


<script>
  document.getElementById('skin-preview').addEventListener('change', function() {
    if (this.value) {
      window.location.href = this.value;
    }
  });
</script>