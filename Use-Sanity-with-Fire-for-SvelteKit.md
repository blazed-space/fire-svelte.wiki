1. Install Sanity Client
```sh
npm i @sanity/client
```
2. Create sanityClient.js
```js
    // sanityClient.js
    import sanityClient from "@sanity/client";

    const client = sanityClient({
    projectId: "YOUR_PROJECT_ID",
    dataset: "YOUR_PROJECT_DATASET",
    apiVersion: "2022-03-24", // choose the API version you want
    useCdn: true,
    });

    export default client;
```
3. Query Sanity (ex. src/routes/index.svelte)
```html
    <script>
        import client from "../sanityClient";

        export const get = async () => {
            const genuses = await client.fetch(/* groq */ `*[
                _type == "genus"
            ][0..10]{
                _id,
                name,
            }`);

            return {
                body: {
                    genuses,
                },
            };
        };
    </script>
```
4. Example using wildcard route (routes/genuses/[_id].js)

```js
    import client from "../../sanityClient";

    export const get = async (event) => {
        // Access the _id from the params object
        const { _id } = event.params;
        const genus = await client.fetch(
            /* groq */ `*[
            _type == "genus" &&
            _id == $_id
            ][0]`,
            { _id }
        );

        if (!genus?._id) {
            return {
            status: 404,
            };
        }

        return {
            body: {
            genus,
            },
        };
    };
```

```html
    <script>
        export let genuses = [];
    </script>

    <ul>
        {#each genuses as genus}
            <li>
                <a href={`/genuses/${genus._id}/`}>{genus.name}</a>
            </li>
        {/each}
    </ul>
```

### Sources
- [Using Sanity in SvelteKit](https://hdoro.dev/sanity-io-to-svelte-kit)