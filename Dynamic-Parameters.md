# Insert Data into \<head>
```html
    <svelte:head>
        <title>Welcome</title>
    </svelte:head>

    <h1>Hello and welcome to my site!</h1>

    <a href="/about">About my site</a>
```

# Dynamic Parameters

> Dynamic parameters are encoded using [brackets]. For example, a blog post might be defined by src/routes/blog/[slug].svelte. These parameters can be accessed in a load function or via the page store.
- **SvelteKit Docs**
> A route can have multiple dynamic parameters, for example src/routes/[category]/[item].svelte or even src/routes/[category]-[item].svelte. (Parameters are 'non-greedy'; in an ambiguous case like x-y-z, category would be x and item would be y-z.)
- **SvelteKit Docs**

An example can be seen below.

1. src/routes/items/[id].js:

```js
    import db from '$lib/database';
    /** @type {import('./__types/[id]').RequestHandler} */
    export async function get({ params }) {
        // `params.id` comes from [id].js
        const item = await db.get(params.id);
        
        if (item) {
            return {
            body: { item }
            };
        }
        
        return {
            status: 404
        };
    }
```

> The job of a request handler is to return a { status, headers, body } object representing the response, where status is an HTTP status code:
* 2xx — successful response (default is 200)
* 3xx — redirection (should be accompanied by a location header)
* 4xx — client error
* 5xx — server error
- **SvelteKit Docs**

2. src/routes/items/[id].svelte:
```html
    <script>
        // populated with data from the endpoint
        export let item;
    </script>

    <h1>{item.title}</h1>
```

### Sources
- [SvelteKit Docs](https://kit.svelte.dev/docs/routing#pages)

# POST, PUT, PATCH, DELETE
> Endpoints can handle any HTTP method — not just GET — by exporting the corresponding function:
```js
    export function post(event) {...}
    export function put(event) {...}
    export function patch(event) {...}
    export function del(event) {...} // `delete` is a reserved word
```
- **SvelteKit Docs**

> These functions can, like get, return a body that will be passed to the page as props. Whereas 4xx/5xx responses from get will result in an error page rendering, similar responses to non-GET requests do not, allowing you to do things like render form validation errors:
1. src/routes/items.js:
```js
    import * as db from '$lib/database';
    
    /** @type {import('./__types/items').RequestHandler} */
    export async function get() {
        const items = await db.list();
        
        return {
            body: { items }
        };
    }
    
    /** @type {import('./__types/items').RequestHandler} */
    export async function post({ request }) {
        const [errors, item] = await db.create(request);
        
        if (errors) {
            // return validation errors
            return {
            status: 400,
            body: { errors }
            };
        }
        
        // redirect to the newly created item
        return {
            status: 303,
            headers: {
            location: `/items/${item.id}`
            }
        };
    }
```
2. src/routes/items.svelte:
```html
    <script>
        // The page always has access to props from `get`...
        export let items;
        // ...plus props from `post` when the page is rendered
        // in response to a POST request, for example after
        // submitting the form below
        export let errors;
    </script>

    {#each items as item}
        <Preview item={item}/>
    {/each}

    <form method="post">
        <input name="title">

        {#if errors?.title}
            <p class="error">{errors.title}</p>
        {/if}

        <button type="submit">Create item</button>
    </form>
```
- **SvelteKit Docs**

### Sources
- [SvelteKit Docs](https://kit.svelte.dev/docs/routing#endpoints-post-put-patch-delete)