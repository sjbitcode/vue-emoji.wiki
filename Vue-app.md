The Vue app is broken up into multiple nested components.

There are 4 routes:
* Homepage - `/`
* About - `/about`
* Api - `/api`
* Contact - `/contact`

## Homepage 
The homepage view (via `/`) is basically the homepage of the Vue app.
This route renders the Emoji component. When the component is created, it displays the search form and a collection of random emojis for display purposed. The actual displaying of emojis is handled by a child component called showEmoji.

## About
The about view (via `/about`) is the about page of the Vue app.
This route renders the About component. This component displays a quick static demo of the the hovering and copying to clipboard feature of two emoji, and also displays some stats information from the API.

## Api
The api view (via `/api`) is the api page of the Vue app.
This route renders the Api component. This component displays some general information about the API and specific information for each endpoint is handled by a child component called showEndpoint.

## Contact
The contact view (via `/contact`) is the contact page of the Vue app.
This route renders the Contact component. This component displays some general text and information about the app and what was used to build the app.