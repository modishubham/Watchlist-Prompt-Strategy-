

OTT App: "Watchlist Feature" A logged-in user can add and remove titles to their Watchlist, view their full Watchlist on a dedicated screen, and see a Watchlist indicator icon on content cards that are already saved.

1. Feature breakdown -

    1. I am creating a watchlist feature in react native. Create a reusable WatchListCard component in landscape style which shows a watchlist item thumbnail image, title, description, button to add content to the watchlist and an indicator which only shows when content is added in watchlist. Use watchlistItem object for this which has parameter title, img_url, description and isAddToWatchlist.

    2. Create API service layer and end-points for getAllContent(), getWatchlist(), addItemToWatchlist(), removeItemFromWatchlist() using axios. This service layer should be generic so that we can call APIs from any screen.

    3. Create a Home screen which shows a list of all contents in FlatList by using getAllContent API from API service and use WatchListCard. Please add all error handling there, If we get empty data then it should show no data found.

    4. If I click on the add button on any card in the flatList then it should add the content to the watchlist and call the appropriate addItemToWatchlist() API. When content is added to watchlist after API success then the button should be converted into remove. And when we click on remove the removeItemFromWatchlist() API should be called. All the changes should be instantly reflected on the screen.

    5. Create a separate watchlist screen which shows a list of contents which are added into the watchlist. Use getWatchlist() API to show the data on the screen and use WatchListCard.

    6. Add React stack navigation logic so then we can move from Home screen to the watchlist screen.



2. Two Full Prompts (CDIR)

Prompt 1 — API Service Layer (Axios)
Context:
We are building a React Native OTT app using TypeScript. We need a reusable API layer using Axios that will be consumed across screens like Home and Watchlist.
Project structure:
src/
├── services/
│    ├── apiClient.ts
│    ├── watchlistService.ts
│    ├── endpoints.ts
Decomposition:
    • Create Axios instance
    • Define endpoints
    • Create reusable service methods
    • Ensure scalability
Instructions:
Create a reusable API service layer using Axios.
Files to create:
1. src/services/apiClient.ts
2. src/services/endpoints.ts
3. src/services/watchlistService.ts
Requirements:
1. apiClient.ts:
   - Create an Axios instance
   - Base URL: https://api.example.com
   - Add request interceptor:
       - Attach Authorization token (mock for now)
   - Add response interceptor:
       - Handle errors globally
       - Return only response.data
2. endpoints.ts:
   Export constants:
   - GET_ALL_CONTENT = '/content'
   - GET_WATCHLIST = '/watchlist'
   - ADD_TO_WATCHLIST = '/watchlist/add'
   - REMOVE_FROM_WATCHLIST = '/watchlist/remove'
3. watchlistService.ts:
   Create functions:
   - getAllContent()
   - getWatchlist()
   - addItemToWatchlist(id: string)
   - removeItemFromWatchlist(id: string)
   Each function should:
   - Use apiClient
   - Be async
   - Return typed response
4. Use TypeScript interfaces:
   WatchlistItem {
     id: string;
     title: string;
     img_url: string;
     description: string;
     isAddToWatchlist: boolean;
   }
5. Do NOT call axios directly in components.
6. Keep code reusable and production-ready.
Prompt 2 — WatchListCard Component
Context:
We need a reusable UI component used in both Home and Watchlist screens.
File:
src/components/WatchListCard.tsx
Decomposition:
    • UI layout (landscape)
    • Props handling
    • Conditional rendering
    • Button interaction
Instructions:
Create a reusable WatchListCard component.
File: src/components/WatchListCard.tsx
Requirements:
1. Use React Native + TypeScript
2. Props:
   {
     item: {
       id: string;
       title: string;
       img_url: string;
       description: string;
       isAddToWatchlist: boolean;
     };
     onAdd: (id: string) => void;
     onRemove: (id: string) => void;
   }
3. UI Design:
   - Landscape card (row layout)
   - Left: Thumbnail image
   - Right:
       - Title (bold)
       - Description (2 lines max)
       - Button (Add / Remove)
4. Button behavior:
   - If isAddToWatchlist = true → show "Remove"
   - Else → show "Add"
5. Indicator:
   - Show a small "✔ In Watchlist" label if item is added
6. Performance:
   - Use React.memo
   - Avoid unnecessary re-renders
7. Styling:
   - Clean, minimal, responsive
8. Do NOT include API calls inside component
   - Only call onAdd/onRemove
Return production-ready code.



3. Plan mode outline

Task: Real-time Add/Remove + UI Sync (Home + Watchlist)
Questions Agent Should Ask:
    • Should UI update optimistically before API success?
    • What happens if API fails? Rollback?
    • Is watchlist stored only in backend or also Redux?
    • Should both screens auto-sync without reload?

Files to Reference:
    • watchlistService.ts
    • HomeScreen.tsx
    • WatchlistScreen.tsx
    • WatchListCard.tsx
    • watchlistSlice.ts 

Expected Plan Steps:
    1. State Strategy
        ◦ Use Redux for global watchlist state
    2. Create Actions
        ◦ addToWatchlist
        ◦ removeFromWatchlist
    3. Optimistic Update
        ◦ Update UI immediately
        ◦ Call API in background
    4. Error Handling
        ◦ If API fails → revert state
    5. Sync Across Screens
        ◦ Use selectors
        ◦ Ensure FlatList re-renders
    6. Component Integration
        ◦ Pass onAdd/onRemove handlers
    7. Edge Cases
        ◦ Duplicate items
        ◦ Network failure
        ◦ Empty state



4. .cursor/rules
    • Ensures modern React Native patterns and avoids legacy class components. Never call axios or API directly inside React components. Always use the service layer.
    • Follow clean code patterns and always handle error cases and keep the UI consistent. All UI components must be reusable and accept props. Avoid hardcoded logic.
    • Always create a flexible UI which should look good on all screen dimensions. Use styleSheet to apply styles on components.



5. AI Failure Anticipation
Issue 1 — Wrong Toggle Logic
Problem: Button doesn’t switch correctly
Catch:
    • Add/remove doesn’t reflect instantly
Fix Prompt:
Fix WatchListCard toggle logic. Ensure button label updates based on isAddToWatchlist state immediately after user action.
Issue 2 — Duplicate Items in Watchlist
Problem: Same item added multiple times
Catch:
    • Check Redux/store state
Fix Prompt:
Ensure addItemToWatchlist checks for existing items before adding. Prevent duplicates in state.



6. One Thing I Learned
The biggest shift is understanding that AI is not great at “big tasks”, but extremely powerful at “well-scoped micro tasks.” Instead of saying “build watchlist feature”, breaking it into smaller tasks like:
    • API layer
    • Component
    • Screen
    • State
results in clean, maintainable, production-level code. Also you should have architecture knowledge so that you can guide AI properly.





