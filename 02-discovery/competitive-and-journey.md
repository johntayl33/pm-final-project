# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Persona 1: A frontline driver who uses RouteLogic to access a route, navigate between stops, and record deliveries in the field.
Persona 2: A dispatcher who assigns or reassigns routes and monitors drivers’ progress on the dashboard.
- **Goal, what is this user ultimately trying to achieve?:** Persona 1: Complete the assigned route efficiently, even when connectivity is poor.
Persona 2: Keep drivers working from current route assignments and trust that the dashboard reflects completed stops.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Persona 1: When there’s no signal, the stop list may not load; if the app crashes, the remaining route can be lost, so drivers rely on screenshots, paper manifests, or calls to the office (UXR-03, UXR-06, UXR-12; BUG-2031, BUG-2050).
Persona 2: Reassignments can take 8–15 minutes to reach drivers, and status updates can lag by 20–60 minutes, so dispatchers use WhatsApp and cannot rely on the board for timely coordination (UXR-02, UXR-09; BUG-2044, BUG-2072).
- **External tools, the outside platforms or tools the user is forced to use:** Persona 1: Screenshots, a paper manifest, and phone calls to the office. A driver also reported texting the dispatcher to mark a stop delivered.
Persona2: A WhatsApp group to coordinate route changes with drivers.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Persona 1:
Screenshot the route before starting or keep a paper manifest as a backup.

Try to load the stop list in RouteLogic, including in areas with poor or no signal.

If the app crashes and loses the remaining stops, call the office.

Ask someone at the office to read the remaining stops from their screen.

Refer to the screenshot or paper manifest if the app is unavailable.
The research confirms these behaviors, though not every driver uses them in this exact order.

Persona2: 
Reassign the route in RouteLogic.

Wait for the change to reach the driver app.

When the driver hasn’t received it, coordinate through the WhatsApp group.

Check the dashboard for driver status, while recognizing that it may not reflect recent deliveries.
The research confirms the use of WhatsApp and stale dashboard statuses, but does not detail a specific manual status-correction process.
- **Core frustration, the exact moment the process feels most “broken”:** Persona 1:The driver loses access to the remaining route—because the app crashes or the stop list won’t load—and has to stop and contact the office just to find out where to go next.

Persona2: The dispatcher makes a route change, but the driver continues with the old assignment because the update hasn’t arrived. The dispatcher also cannot rely on the dashboard to show whether a stop has been completed.
- **The evidence, a specific quote or behavior from the research that proves this:** Persona 1: Elena said, “The app crashed mid-route and lost my remaining stops. I had to call the office to read them to me off a screen.” A rural-route driver said the app was “useless offline” and that she screenshots her route as a backup; five of seven drivers keep a paper manifest “just in case the app dies.” (UXR-03, UXR-06, UXR-12)

Persona2: A dispatcher said, “We keep a WhatsApp group as the real system” because drivers may not see reassignments for “ten, fifteen minutes.” Another dispatcher said a stop can still show “in progress” an hour after delivery and, “I can’t trust the board.” (UXR-02, UXR-09; BUG-2044, BUG-2072)
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/johntayl33/pm-final-project/blob/main/02-discovery/velocity_future_state_journey.html

