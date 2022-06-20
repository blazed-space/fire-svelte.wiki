# Slot (Required to be Present)
```html
    <!-- Widget.svelte -->
    <div>
        <slot name="header">No header was provided</slot>
        <p>Some content between header and footer</p>
        <slot name="footer"></slot>
    </div>

    <!-- App.svelte -->
    <Widget>
        <h1 slot="header">Hello</h1>
        <p slot="footer">Copyright (c) 2019 Svelte Industries</p>
    </Widget>
```

# \$$slots (Conditional)
```html
    <!-- Card.svelte -->
    <div>
        <slot name="title"></slot>
        {#if $$slots.description}
            <!-- This <hr> and slot will render only if a slot named "description" is provided. -->
            <hr>
            <slot name="description"></slot>
        {/if}
    </div>

    <!-- App.svelte -->
    <Card>
        <h1 slot="title">Blog Post Title</h1>
        <!-- No slot named "description" was provided so the optional slot will not be rendered. -->
    </Card>
```

### Sources
- [Svelte Docs](https://svelte.dev/docs#template-syntax-slot-slot-name-name)

# Accept Query Parameter from URL
```html
    <script>
        import { page } from '$app/stores'
        const email = $page.url.searchParams('email')
    </script>
```

### Sources
- [Accept Query Parameters](https://stackoverflow.com/questions/66637632/access-url-query-string-in-svelte)