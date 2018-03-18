When each component is created, it makes some calls to the server to get data. Some components even utilize the same data, and make the same repeated calls once created. This results in unnecessary calls to the server!

One way to handle this is to use Vuex to store the state of the Vue app. Data that is reused between components, or data that is likely to be accessed again can be stored in the Vuex store. 

### Emoji Component
* requests `/homepage?flat=true`
* requests `/categories`

### About Component
* requests `/stats`

### Api Component
* requests `/emoji?q=smile&limit=2`
* requests `/stats`
* requests `/categories`

From the above lists, we can see that there are duplicate requests such as `/stats` and `/categories`. The other two endpoints, `/homepage?flat=true` and `/emoji?q=smile&limit=2` are called for fetching initial data to display, so we would want to store that data too since it will be needed anytime the corresponding view is accessed.

