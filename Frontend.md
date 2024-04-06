## Routing

We have chosen React Router to implement routing for Trofos. React Router is the go-to library for frontend routing in React applications. It offers a flexible and extensible system for managing URLs and dynamically rendering different components based on the URL. A tree diagram of the routes available is given below.

Routes can be protected using AdminProtected or CourseManagerProtected component. Currently, these routes/outlets are protected:

- Admin Protected: /admin
- Course Manager Protected: /course/:courseId/milestones, /course/:courseId/statistics, /course/:courseId/settings

## Main Layout
The layout of a web application is critical to the overall user experience. Therefore, it is important for us to consider many aspects when choosing a suitable layout for our users.

The main layout uses a classic header with sidebar layout commonly used in web applications such as Jira. This layout is provided by ant design with slight modifications. Overall, the chosen layout provides a clear and intuitive way for users to navigate and interact with the application's content and functionality. This could lead to higher usability of our application.

This layout is also responsive, and we have made our components as responsive as possible so that users with smaller screen sizes can use our application with ease. For example, the sidebar collapses for small screen sizes and can be toggled.

![image](https://github.com/Project-Trofos/trofos/assets/12196891/568db27f-2920-4c68-991d-0d28da93ee52)


In terms of implementation, the page layout is rendered as shown in the above example. The MainLayout.tsx contains an Outlet, which is rendered using Project.tsx. Project.tsx contains the page header and the tab control, as well as an Outlet. This Outlet is rendered with ActiveScrumBoardPage.tsx, which shows the scrum board. This nested layout enhances extensibility and code reusability.

Overall, our layout provides users with an intuitive and efficient way to interact with Trofos.

## Querying

When building a web application, efficient communication between the frontend and backend is essential for a fast and responsive user experience. In Trofos, querying to the backend is accomplished using the Redux Toolkit Query (RTK Query) library, which provides an easy-to-use API query and caching system.

RTK Query allows us to query the backend API and cache the results, which can drastically reduce the number of queries that the frontend needs to make. This improves the performance of the application and reduces the load on the backend server.

API endpoints are defined in the /src/api directory, where each logical entity is organized into one file for code splitting. All of the endpoints are then injected into trofosApiSlice, which is a centralized store that manages all of the API queries and caching for the application.

To build an endpoint for query/mutation, we use the EndpointBuilder provided by RTK query. This builder provides a flexible and easy-to-use system for defining query parameters such as the URL, HTTP method, request body, and credentials.

Some of the notable parameters we used and their functions are:

- query (querying)
- providesTags (caching)
- invalidateTags (caching)
- onQueryStarted (optimistic update)

### Tags

One notable feature of RTK Query is its use of tags to manage query results and caching. When a query is complete, the result is stored and tagged with a unique identifier. Developers can then use these tags to selectively invalidate or refetch data, which can help keep the application's data up to date and reduce the number of unnecessary queries.

### Optimistic Update

In addition, RTK Query also provides support for optimistic updates, which can improve the perceived performance of the application. This feature allows developers to update the frontend UI immediately after a user action, before the query to the backend has completed. This optimistic update is used in the draggable components (kanban board and sprint listing card) to make the experience more seamless for the user. For example, drag and drop update of kanban board card is immediately reflected in the frontend instead of waiting for backend response.

Overall, the use of RTK Query in this application provides a robust and efficient system for querying the backend API and managing caching. By using tags, optimistic updates, and other features provided by the library, we can create a responsive user experience.

## Realtime Update

Real-time updates are a critical aspect of many modern web applications. This is especially true for our application. In Trofos, Socket.io is used on the frontend to achieve real-time updates for sprints, backlogs, scrum board, and retrospective, so that users can see changes and updates in real-time without the need to refresh the page.

To achieve real-time update, we understand that there are generally three methods:

1. **Polling**
   Polling is the most basic approach to achieving real-time updates. In this method, the client periodically sends requests to the server to check for new updates. This is achievable in our frontend application using the pollingInterval option in RTK Query's useQuery hook. Polling has severe drawbacks. It is very resource-intensive as the client sends a large number of requests to the server. Moreover, as there is a delay between the request and the response, polling is not "real" real-time update.

2. **Long Polling**
   Long polling is an improvement on the basic polling method. In this method, the client sends a request to the server, and the server keeps the connection open and only responds when new data is available. Once new data is available and the server responded, the client will send another new request to continue the process. Long polling is better than polling in terms of resource usage, but it can still be a little resource-intensive, as the server must keep a connection open for each client.

3. **WebSocket**
   Lastly, WebSockets provide an efficient way to achieve real-time updates. Using WebSocket, the client establishes a persistent and bi-directional connection with the server. This allows the server to send new data to the client as soon as it becomes available. Socket.io is a library that wraps around WebSocket API and provides many useful functions for building real-time applications. We have chosen to use Socket.io to provide real-time functionalities in Trofos due to its reduced server load and scalability. We have chosen to only use Socket.io to signal client refetch, instead of sending the update via the socket.

   It works as follows:
   - When a client opens the page, it emits a subscribe message of update event of a certain update type and room id.
   - When a client updates a relevant entity, it emits an update event.
   - The update event is broadcasted by the server to all clients with the same room id.
   - If a client receives an update event with the same room id and update type, it will invalidate its cache and force a refetch.
   - When a client leaves the page, it will emit an unsubscribe message to the backend.

## Testing

In order to increase confidence in the correctness and stability of our platform, we need to test our components thoroughly using unit and integration tests.

In Trofos, frontend testing is done using Jest test runner and React Testing Library. The tests are written to test the functionality of the component and not the implementation. We have written a variety of tests, including component unit tests, React hook tests, as well as snapshot tests.

Here's a official quick start guide to get you started: [React Testing Library Example Intro](https://testing-library.com/docs/react-testing-library/example-intro)

### API Mocking

For mocking actual API calls to the backend, we use Mock Service Worker. Mock Service Worker (msw) is able to intercept requests in the Jest environment and enables us to reuse the same set of mock APIs for many tests.

The handler functions for mock API can be found under packages\frontend\src\mocks\handlers.ts.

### Component Mocking

A caveat to testing ant design components is that antd uses many wrappers around the actual dom element such that it is hard to fire event and test for updates accurately. This is why we have mocked several commonly used antd components so that their behaviors can be easily tested using react testing library.

The mocks can be found under packages\frontend\src\mocks\antd.tsx.

### Rich Text Editor

The text editor can be found in packages\frontend\src\components\editor.

In order to allow users to use rich text, we have used the library Lexical.js, which is a new text editor framework used by Facebook.

Lexical is minimal and requires each rich text feature, such as list and table, to be added as a plugin. There are many example plugins on the GitHub repository, and we have referenced many of them to provide the basic functionalities. Due to the open-ended nature of plugins, we can extend the editor to support future extension with ease.

Currently, we have implemented the following functionality:

- History (undo, redo)
- Table
- Markdown shortcuts
- Markdown view (currently disabled)
- Formatting (bold, italicize, code block, alignment, etc.)
- List (unordered, ordered, checklist)
- Max length limit

### Serialization and Deserialization

There are two ways to serialize and deserialize the editor state, via HTML or JSON. We have tested using HTML, but some of the formatting is lost after serializing to HTML. Therefore, we have decided to serialize the editor state into JSON instead and store that to the backend.

### Displaying Rich Text

Rich text can be displayed using the same editor if the initial state is provided and the isEditable prop is set to false. This is in line with the recommendation of the Lexical.js documentation.
