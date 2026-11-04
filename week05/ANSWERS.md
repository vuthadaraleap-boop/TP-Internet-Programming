# Week 5 Answers

1. **Refreshing on /events/2.**
   In development the Vite dev server answered. For any address that is not a real file it falls back to index.html, and then Vue Router reads the address and shows the right page. In production the web server must do the same: send every unknown path to index.html. Without that rule, a refresh on /events/2 returns a 404 from the server.

2. **The guard and /events/new.**
   Yes, a student can still create an event. The guard only runs in the browser, so a student can call the API directly (for example with Postman or fetch in the DevTools console) or change the role in the browser. The server must stop them: the API must check who is calling and return 403 for anyone who is not an organiser.

3. **watch with immediate: true instead of onMounted.**
   onMounted runs once, when the component is created. Going from /events/2 to /events/3 reuses the same component, so onMounted would not run again and the page would keep showing event 2 under the address of event 3. A watch on the id with immediate: true loads the event when the page opens and again every time the id changes.

4. **storeToRefs instead of const { events } = store.**
   Destructuring copies the current value, so events becomes a plain array that is no longer connected to the store. When the store later gets a new list (for example after fetchAll), the page would not update. storeToRefs gives refs that stay linked to the store state, so the template updates. Actions such as fetchAll can be destructured directly, because they are functions and not state.

5. **Two requests when booking.**
   If the POST works and the PATCH fails, the booking is saved but the event's seat count is not increased. The page then shows seats that are really taken, the event can be overbooked, and a retry would create a duplicate booking. The server can avoid this by doing both steps in one transaction on one endpoint, so either both changes are saved or neither is, and by checking the free seats inside that transaction.
