1. Install Firebase and create config files
```sh
firebase init
```
2. Import Firebase & Firestore, Config, and Query DB
```html
    <script>
        import "firebase/app";
        import { getFirestore, collection, getDocs } from 'firebase/firestore/lite';
        import { initializeApp } from 'firebase/app';
            const firebaseConfig = {
            apiKey: "{API KEY}",
            authDomain: "{AUTH DOMAIN}",
            projectId: "{PROJECT ID}",
            storageBucket: "{STORAGE BUCKET}",
            messagingSenderId: "{SENDER ID}",
            appId: "{APP ID}",
            measurementId: "{MEASUREMENT ID}"
        };
        const app = initializeApp(firebaseConfig);
        // Write Functions for each Query
            async function getProjects() {
            const db = getFirestore(app);
            const projectsCol = collection(db, '{COLLECTION}');
            const projSnapshot = await getDocs(projectsCol);
            const projectList = projSnapshot.docs.map(doc => doc.data());
            return projectList;
        }
        let limit = 4;
        let index = 0;
        let moreButton = false;
        /**
            * @type {import("firebase/firestore/lite").DocumentData[]}
        */
        let projectsFull = [];
        /**
            * @type {import("firebase/firestore/lite").DocumentData[]}
        */
        let projects = [];
        // Bind Query Function On Mount
        onMount(async () => {
            projectsFull = await getProjects();
            projects = projectsFull.slice(0, limit);
            index += limit;
            if(index != projectsFull.length){
                moreButton = true;
            }
        });
        // Load More Items
        function loadMore(){
            index += limit;
            projects = projectsFull.slice(0, index);
            if(index == projectsFull.length){
                moreButton = false;
            }
        }
    </script>
    <section>
        <div>
            <h1>
                Our Projects
            </h1>
            <!-- 
                On mount function will asyncronously load elements, which will be iterated over,
                exiting as an "array" object on the "projects" variable.
            -->
            <div>
                {#each projects as project}
                    <a href="{project.url}">
                        <div>
                            <img src="{project.image}?w=80&h=80" alt="">
                            <h1>
                                {project.name}
                            </h1>
                            <p>
                                {project.version}
                            </p>
                        </div>
                    </a>
                {:else}
                    <div>
                        <!-- Empty State -->
                    </div>
                {/each}
            </div>
            <div>
                {#if moreButton == true}
                    <button on:click={loadMore}>
                        Load More
                    </button>
                {:else}
                    <span class="hidden">
                        All content loaded.
                    </span>
                {/if}
            </div>
        </div>
    </section>
```

### Sources
- [Building CRUD Apps with Firebase and Svelte](https://blog.logrocket.com/building-crud-application-svelte-firebase/)
- [Firebase Docs](https://firebase.google.com/docs/build)
- [Svelte Docs](https://svelte.dev/docs)