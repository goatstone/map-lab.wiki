Welcome to the map-lab wiki!

## Naming Conventions for DOM selection

```
<section
  data-component-name="drawer-container" // lower-case dash version of component name
  data-id={id}
>
...
</section>
```

Example DOM query
```
[...document.querySelectorAll('[data-component-name="drawer-container"] [data-component-name="toggle"]')].map(e => e.click())
```