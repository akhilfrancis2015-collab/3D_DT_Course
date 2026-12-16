# Midterm Assignment – Answer Sheet

## **Student name: Akhil Francis Thekkan**

## **Student Number : s3816265**

Project: UT Transit Twin – Real-time 3D bus tracking and student mobility decision support**
---



#### Preparation: existing Digital Twins

###### Example 1: Helsinki Bus Terminal Digital Twin

Link for access: [Project demonstration and documentation](https://www.ifcvieweronline.eu/blog/bus-terminal-digital-twin-mqtt/)

|Question|Answer|
|-|-|
|What is the goal of the Digital Twin?|To connect a 3D model of bus terminal infrastructure with live vehicle information so that changes in the physical transport system can be represented digitally.|
|What questions can it answer?|Where are the tracked buses in relation to the terminal? Which vehicles are approaching or present at the terminal?|
|What is positive?|The combination of live vehicle information and 3D infrastructure gives the user spatial context that a timetable alone cannot provide.|
|What would you have done differently?|I would extend the coverage to complete bus routes and add walking directions, upcoming departures and information about whether a passenger can reach a stop in time.|
|Who are the target audience and stakeholders?|Passengers, transport operators, terminal managers and mobility planners.|
|How are outcomes measured?|Potential operational indicators are bus arrivals, departures and terminal occupancy. Official project evaluation indicators have not been established for this review.|

###### Example 2: OVatlas – Live Public Transport Map of the Netherlands

Link for access: [OVatlas](https://ovatlas.nl/)

|Question|Answer|
|-|-|
|What is the goal of the Digital Twin?|To provide a continuously updated spatial representation of public transport operations in the Netherlands.|
|What questions can it answer?|Where is a vehicle, which direction is it travelling, and what service or upcoming stop information is available?|
|What is positive?|Different public transport services can be explored in one map, making vehicle movements easier to understand.|
|What would you have done differently?|I would develop a local 3D environment for the university, integrate pedestrian accessibility and distinguish observed bus locations from estimated movement between updates.|
|Who are the target audience and stakeholders?|Passengers, commuters, students, visitors and transport researchers.|
|How are outcomes measured?|Relevant mobility indicators include upcoming departures, vehicle locations and service delays. Official evaluation indicators have not been verified.|

OVatlas is a related live transport monitoring platform rather than a complete 3D Digital Twin. It is included as a functional reference for live vehicle tracking. If the course requires two strictly defined 3D Digital Twins, this example should be replaced.



1. ### Decision Making

\---

#### 1.1 Your study case



**Study case:** Real-time 3D public transport monitoring for University of Twente students, focusing on bus lines 1 and 9 in the Enschede–University of Twente–Hengelo area.

Students often need to decide whether to leave for a bus stop immediately or wait for the next departure. A timetable gives an expected arrival time, but it does not always help a student understand where the bus is or whether there is enough time to walk to the stop. I propose a Digital Twin that brings these pieces of information together in one interactive 3D environment.

Line 1 is relevant to travel within and towards the university campus, while line 9 serves the corridor between Enschede and Hengelo, including the university entrance area. The current routes, directions and stops will be confirmed from the transport feed before implementation. The [University of Twente accessibility information](https://www.utwente.nl/en/about-us/campus/contact-route/accessibility/) provides a starting point.

What is your Digital Twin goal?

My goal is to help students find the next suitable bus, identify a convenient boarding stop and decide when to leave their current location. Actual bus positions will be connected to virtual buses in a 3D representation of the study area. Buildings, roads, stops and pedestrian routes will provide geographical context.

I intend to synchronize bus positions every 10–20 seconds where the data provider supports this frequency. Between observations, the virtual bus will continue moving along its designated route using an estimated operating speed constrained by the road speed limit and stopping behaviour. The system will correct the estimated position when a new observation arrives. This avoids a bus remaining visually stationary and then jumping across the map, while making clear that estimated movement is not a new GPS measurement.

What questions can your Digital Twin answer?

* Where is my bus currently, and in which direction is it travelling?
* What is its next stop and destination?
* Which stops serving lines 1 and 9 are accessible from my location?
* How far and how long do I need to walk to a suitable stop?
* Which buses are approaching, and when are they expected to arrive?
* Is my bus delayed compared with its schedule?
* Do I have enough time to reach the stop before departure?
* When should I leave, and what is my next alternative if I miss the bus?
* Which available direct journey has the earliest expected arrival at my destination?
* Is the displayed vehicle position observed, estimated or outdated?

Who are your target audience and stakeholders?

|Stakeholder|Who are they?|What would make them happy?|What do they demand from a Digital Twin?|Geoinformation literacy|Domain knowledge of the theme|
|-|-|-|-|-|-|
|UT students|Students commuting between accommodation, campus and the city|Fewer missed buses and less unnecessary waiting|Nearby stops, live positions, arrival times and walking directions|Medium – familiar with navigation apps|Medium – everyday transport experience|
|International students|Students unfamiliar with the local transport network|Clear and understandable travel information|English interface, destinations and recognizable landmarks|Low–medium – varying map experience|Low – limited local route knowledge|
|University staff|Academic and administrative commuters|Predictable travel times|Delays, upcoming departures and alternatives|Medium – familiar with digital maps|Medium – commuting experience|
|Visitors|People visiting the campus|Easy orientation and access|Campus landmarks, boarding stops and walking routes|Low – may not use GIS|Low – unfamiliar with campus services|
|Students with reduced mobility|Passengers who may require more time or accessible paths|Suitable walking routes and enough boarding time|Adjustable walking speed and accessibility information where available|Low–medium – varying experience|Medium – knowledge of personal travel needs|
|UT campus management|Teams responsible for campus access and mobility|Improved campus connectivity|Walking accessibility and transport coverage|Medium–high – campus spatial information|High – campus mobility responsibilities|
|Transport operator|Organization operating the selected services|Clear passenger information|Correct routes, vehicle locations and service status|Medium–high – transport network experience|High – operational knowledge|
|Local authorities|Municipal and regional mobility planners|Better understanding of transport accessibility|Coverage and accessibility information|High – spatial planning experience|High – transport planning knowledge|

Summary of the user requirements: what are the expected outcomes and measurements?

The main requirement is actionable travel information rather than simply a moving bus on a 3D map. Students should be able to select their location and destination, compare nearby boarding stops, see approaching buses and understand whether they can reach a stop before departure. The application should show the next suitable alternative if the first bus is unlikely to be reached. Route direction, delay, walking distance, walking time, expected arrival and data freshness should be visible. The 3D environment should help users recognize the location of stops relative to familiar buildings and roads. These requirements are proposed from the study case, not yet validated through stakeholder interviews.

**How will you measure these outcomes?**

|Indicator name|Description|Unit of measurement|Frequency|
|-|-|-|-|
|Walking distance|Shortest pedestrian network distance from the selected origin to each candidate stop|m|Each origin or stop selection|
|Walking time|Network walking distance divided by selected walking speed|min|Each journey request|
|Upcoming departures|Number of suitable departures at the selected stop within the next 30 minutes|Count|Each trip update|
|Bus arrival countdown|Time until the predicted arrival at the selected stop|min, s|Each trip update; countdown between updates|
|Remaining route distance|Distance along the designated bus route to the selected upcoming stop|m|Each vehicle state update|
|Service delay|Predicted arrival minus scheduled arrival at the selected stop|min|Each trip update|
|Bus-catching margin|Time until boarding closes minus walking time and safety buffer|min|Each relevant user or trip update|
|Expected waiting time|Time between reaching the boarding stop and expected bus departure, for feasible journeys|min|Each journey request or trip update|
|Total journey duration|Walking, waiting, in-vehicle and final walking time for a feasible direct journey|min|Each journey request or trip update|
|Alternative departure interval|Difference between the recommended departure and the next suitable departure|min|Each trip update|
|Campus accessibility|Share of selected campus buildings within five minutes' network walking distance of a stop serving line 1 or 9|%|When network or stops change|

The main decision indicator is the bus-catching time margin:

M = T\_b − T\_w − T\_s

Here, T\_b is the time until expected boarding closes (departure time, or arrival time as a conservative fallback), T\_w is walking time and T\_s is a safety buffer, initially one minute.

|Margin|Interpretation|
|-|-|
|At least 2 minutes|Sufficient estimated time|
|0 to less than 2 minutes|Limited time; leave now|
|Less than 0 minutes|Unlikely to catch the bus; show an alternative|

For instance, a bus expected in eight minutes, a four-minute walk and a one-minute buffer give a three-minute margin. These thresholds are initial design assumptions, not guarantees that a passenger will catch a bus.



2. ### Collection and Interactions

\---

#### 2.1 Data needs

|Data needed|Purpose in the Digital Twin|Available?|Open source or proprietary|Source and link|How you will collect or access it|
|-|-|-|-|-|-|
|Real-time vehicle positions|Synchronize buses with physical vehicles|Partly – route coverage untested|Open transport feed, terms to check|[NDOV Loket](https://www2.ndovloket.nl/realtime)|Subscribe to BISON KV6 or use a suitable GTFS-RT feed|
|Static GTFS|Identify operators, trips, directions and service dates|Yes|Open data|[OpenOV GTFS](https://gtfs.ovapi.nl/)|Download GTFS ZIP and filter selected services|
|Route geometry|Constrain bus movement|Partly – shape completeness to check|Open data|[OpenOV GTFS](https://gtfs.ovapi.nl/)|Extract shapes.txt|
|Bus stops|Boarding locations and stop sequences|Yes|Open data|[OpenOV GTFS](https://gtfs.ovapi.nl/)|Extract stops.txt and stop\_times.txt|
|Scheduled arrivals and departures|Compare planned and actual service|Yes|Open data|[OpenOV GTFS](https://gtfs.ovapi.nl/)|Parse stop\_times.txt and service calendars|
|Real-time arrivals and delays|Upcoming departure predictions|Partly – coverage to test|Open transport feed|[NDOV Loket](https://www2.ndovloket.nl/realtime)|Access departure or trip updates|
|Road network|Road geometry and movement context|Yes|Open data|[PDOK](https://www.pdok.nl/) / [OSM](https://www.openstreetmap.org/)|Download or extract study area|
|Road speed limits|Upper constraint for simulated speeds|Partly|Open data|[OpenStreetMap](https://www.openstreetmap.org/)|Extract maxspeed tags and match route segments|
|Pedestrian network|Walking routes and accessibility|Yes|Open data|[OpenStreetMap](https://www.openstreetmap.org/)|Extract walkable network with OSMnx|
|3D buildings|Campus and urban context|Yes|Open data|[3DBAG](https://3dbag.nl/)|Download suitable models or tiles|
|Terrain elevation|Ground elevation and placement|Yes|Open data|[AHN](https://www.ahn.nl/)|Download terrain data for study area|
|Topographical features|Roads, water and green spaces|Yes|Open data|[PDOK](https://www.pdok.nl/)|Extract relevant BGT data|
|Campus landmarks|Recognizable origins and destinations|Yes|Public information / open spatial data|[UT campus](https://www.utwente.nl/en/about-us/campus/)|Identify buildings and entrances|
|User location|Starting point for accessibility|Yes, with permission|User-provided|[Browser Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)|Request permission or allow manual selection|
|Historical observations|Estimate speeds and evaluate predictions|Partly|Self-collected from permitted feeds|[NDOV Loket](https://www2.ndovloket.nl/realtime)|Record selected vehicle observations during development|
|Service disruptions|Identify cancellations and diversions|Partly|Open transport feed|[NDOV Loket](https://www2.ndovloket.nl/realtime)|Process available service and trip messages|
|3D bus model|Visual representation of vehicles|Yes|Self-created or openly licensed|[Blender](https://www.blender.org/)|Create lightweight GLB/glTF model|

The first technical task will be to test the live feed for both bus lines, check timestamps, identify active trips and measure the actual interval between vehicle observations. BISON KV6 is a candidate for live vehicle positions; KV15/KV17 and departure feeds may provide additional service information. GTFS-Realtime is an alternative if the required vehicle and trip data are available. The project will not assume that polling every ten seconds produces fresh GPS data every ten seconds.



3. ### Process and Analysis

\---

#### 3.1 How can the data interact with each other?

Static spatial data provide the physical context of the twin, while static GTFS data describe the planned public transport network. Real-time observations update the dynamic state of each bus. The pedestrian network connects the user's location to potential boarding stops. Combining these datasets makes it possible to move from vehicle monitoring to individual travel recommendations.

|Data combination|Interaction|Result|
|-|-|-|
|Buildings + terrain + topography|Spatial integration|3D geographical environment|
|GTFS routes + stops + trips|Relational joins|Directed services and ordered stops|
|Live vehicle positions + trip geometry|Map matching|Observed progress along the correct route|
|Consecutive observations + timestamps|Speed estimation|Recent operating speed|
|Estimated speed + road speed limits|Movement constraint|Plausible estimated motion|
|Route progress + stop sequence|Network analysis|Next stop and remaining distance|
|Timetable + real-time trip information|Temporal comparison|Delay and expected arrivals|
|User location + pedestrian network|Shortest-path analysis|Walking distance and time|
|Walking time + expected departure|Time comparison|Bus-catching margin|
|Destination + available trips|Journey ranking|Recommended bus and alternative|
|Estimated position + new observation|State correction|Updated virtual bus position|

#### 

#### 3.2 How can you process the data?

Step 1 – Prepare the study area and 3D environment

Define the study extent around the selected routes and obtain buildings, terrain, roads and pedestrian paths. Clip the datasets and harmonize their coordinate systems. EPSG:28992 (RD New) will be used for metric spatial analysis, while EPSG:4326 will be used for geographical data exchange where appropriate. Building models and terrain will be prepared for CesiumJS, with lightweight bus models placed on the road surface.

Step 2 – Prepare static transport data

Read `agency.txt`, `routes.txt`, `trips.txt`, `stops.txt`, `stop\\\_times.txt`, `shapes.txt` and the available service calendar files. Filter the correct operator and route identifiers, since route numbers alone are not unique nationally. Preserve direction, stop order, service date and trip geometry. Handle GTFS times beyond midnight and use the local Europe/Amsterdam time zone consistently.

Step 3 – Receive and associate live observations

A Python backend will receive real-time messages and associate each observation with an active vehicle and trip. The vehicle state will include its identifier, route, direction, location, observation timestamp, estimated speed, next stop, delay and data status where available. Duplicate or out-of-order observations will be rejected. Joining BISON identifiers to GTFS trips may require a separate mapping step, which will be tested first.

Step 4 – Map matching

Project the latest observed location onto the corresponding trip shape. Represent the bus position as distance along that shape rather than as an unconstrained point. Previous progress, direction and stop sequence will help avoid incorrect matches at intersecting or overlapping roads. Large deviations, such as possible diversions, will be flagged instead of forcing an unreliable match.

Step 5 – Continuous movement between observations

This is the central simulation component of the project. A bus should continue moving smoothly between actual observations, rather than jumping from one reported position to another. Recent observations will be used to estimate speed along the route:

v\_obs = (s\_2 − s\_1) / (t\_2 − t\_1)

where s\_1 and s\_2 are successive route distances and t\_1 and t\_2 are observation times. Recent valid speeds can be smoothed to reduce GPS noise. Simulated speed will be non-negative and capped by the applicable road speed limit:

v\_sim = max(0, min(v\_estimated, v\_roadlimit))

The predicted progress over a short interval is:

s\_predicted(t) = s\_last + v\_sim × Δt

This simple expression applies within a segment with approximately constant speed; the model will recalculate when the bus enters another segment or approaches a stop. A road speed limit is an upper bound, not a claim about actual bus speed. If a limit is missing, a conservative documented fallback will be used.

For example, a bus estimated to travel at 36 km/h (10 m/s) could move approximately 200 m in 20 seconds on a road with a 50 km/h limit, provided it does not stop or encounter another constraint. If the next observation shows only 185 m of progress, the model will reconcile the 15 m difference. Small corrections can be smoothed visually, while larger corrections may require immediate repositioning.

|Condition|Model behaviour|
|-|-|
|Normal movement|Advance along trip shape using estimated operating speed|
|Approaching a stop|Reduce speed when supported by stop and arrival information|
|Stationary bus|Hold position when indicated by observations or stop status|
|Departure from stop|Resume movement based on available evidence|
|Change in road speed limit|Adjust the upper speed constraint|
|New observation|Reconcile estimated and observed position|
|Missing updates|Mark position as estimated, then stale after a limited prediction horizon|
|Prolonged interruption|Stop extrapolating and retain last known position with timestamp|
|Diversion or cancellation|Flag route mismatch or remove cancelled trip from recommendations|

|Process|Proposed frequency|
|-|-|
|Actual observations|Whenever published by the transport provider|
|Frontend synchronization|On new data, targeting 10–20 seconds where supported|
|Estimated movement calculation|Every 0.1–1 second|
|Visual animation|Continuous browser animation frames|
|Arrival and recommendation updates|Whenever relevant data change|

An initial maximum extrapolation horizon of 30–60 seconds will be tested. The interface will explicitly distinguish observed, estimated and stale states. A simple evaluation will predict positions between recorded observations and compare them with subsequently received positions to quantify estimation error.

Step 6 – Identify nearby stops and calculate walking accessibility

Users can select a location manually or share their location with permission. Candidate stops serving the selected routes will be identified using spatial proximity, then ranked by network walking distance rather than straight-line distance. Dijkstra's algorithm can calculate the shortest path on a pedestrian graph.

T\_w = D\_w / V\_w

The initial walking speed will be 1.2 m/s, adjustable by the user. Distances and time units will be converted consistently. Stops in the wrong direction or not serving the chosen destination will be excluded from journey recommendations.

Step 7 – Estimate upcoming arrivals

Operator-provided predictions will take priority. If these are unavailable, the system may estimate short-term arrival times from remaining route distance, representative segment speeds and intermediate dwell times:

ETA = T\_current + Σ(L\_i / v\_i) + Σ(T\_dwell,j)

Here, L\_i denotes remaining segment length, v\_i is a positive representative travel speed, and T\_dwell,j represents intermediate stop duration. When a reliable estimate cannot be produced, the timetable will be shown as scheduled information rather than a live prediction. Arrival estimates will be labelled according to their source.

Step 8 – Recommend a suitable journey

Calculate the bus-catching margin for candidate stops and upcoming departures. Compare feasible direct journeys using:

T\_total = T\_walk + T\_wait + T\_bus + T\_finalwalk

The recommended journey will prioritize the earliest expected destination arrival while retaining a sufficient boarding margin. The next feasible departure will be presented as an alternative. The initial prototype will focus on direct journeys using lines 1 and 9, rather than a complete multimodal journey planner.

Step 9 – Integrate the interactive 3D environment

Use CesiumJS to display the 3D environment, moving vehicles, stops, routes and walking paths. A FastAPI backend can deliver vehicle states and predictions through a WebSocket connection. The browser will animate vehicle movement locally between state updates. User locations will not be retained unnecessarily. Historical vehicle records may be stored for evaluation subject to feed terms.

#### 

#### 3.3 Flowchart

Flowchart saved in midterm/figures/flowchart.png

#### 

#### 3.4 Methods and tools

|Step|Method|Tool|Why this choice?|
|-|-|-|-|
|Spatial data collection|Download and API access|PDOK, OSM, 3DBAG, AHN|Relevant open geographical data|
|Spatial preprocessing|Clipping, reprojection, joins|QGIS, GeoPandas|Familiar and reproducible spatial processing|
|Transit data preparation|GTFS relational table processing|Python, Pandas|Efficient route and trip filtering|
|Real-time collection|Stream subscription or feed decoding|PyZMQ, GTFS-Realtime bindings|Supports candidate transport data interfaces|
|Map matching|Linear referencing with route context|Shapely, GeoPandas|Keeps movement on the assigned trip shape|
|Speed estimation|Route distance and timestamp analysis|NumPy, Python|Simple and interpretable model|
|Speed-limit integration|Road segment matching|OSM, GeoPandas|Constrains simulated movement|
|Movement prediction|Route-constrained dead reckoning|Python, JavaScript|Continuous motion between observations|
|State correction|Reconciliation and smoothing|JavaScript, CesiumJS|Reduces unnecessary position jumps|
|3D modelling|Lightweight vehicle model|Blender, glTF/GLB|Web-compatible moving objects|
|3D visualization|Terrain, buildings and dynamic entities|CesiumJS|Interactive geographical 3D scene|
|Pedestrian graph|Walkable network extraction|OSMnx|Uses mapped pedestrian paths|
|Nearby stop search|Spatial index|GeoPandas|Efficient candidate selection|
|Walking analysis|Dijkstra shortest path|NetworkX|Network-based travel distance|
|Arrival estimation|Operator ETA with fallback model|Python|Prioritizes existing real-time predictions|
|Journey recommendation|Time-based rule comparison|Python|Transparent decision logic|
|Backend|REST API and WebSocket|FastAPI|Supports continuous state updates|
|Frontend|Browser application|HTML, CSS, JavaScript|No specialized GIS software required|
|Data storage|Lightweight structured storage|SQLite, GeoPackage|Suitable for a small prototype|
|Version control|Repository documentation|GitHub|Reproducible development and submission|

### 

4. ### Insights

\---

#### 4.1 UI mockup

Created using PowerPoint and updated as `figures/ui/\_mockup.png`. (Map inside the UI Interface is created using ChatGPT)

#### 4.2 User interaction and expected outcomes

How does the user interact with the Digital Twin?

The application opens with an interactive 3D map of the selected transport corridors. Users can filter line 1, line 9 or both, and select an individual bus to view its direction, next stop, delay and latest observation time. They can provide their current location or select an origin manually, then choose a destination. The system identifies suitable nearby stops, calculates walking routes and compares upcoming departures. The recommended bus and an alternative are shown together with the time available to reach the stop. Users can follow the chosen vehicle as it moves through the 3D scene and see revised recommendations when new transport information arrives.

For example, consider a student travelling from the ITC building to Enschede Central Station. The following numbers illustrate how the recommendation would work; they are not measured travel times.

|Parameter|Bus 1|Bus 9|
|-|-:|-:|
|Walking time|4 min|6 min|
|Time until expected boarding|8 min|7 min|
|Safety buffer|1 min|1 min|
|Bus-catching margin|3 min|0 min|
|Expected total journey|24 min|27 min|
|Recommendation|Sufficient time|Limited time|

In this hypothetical case, bus 1 is recommended because it provides a larger boarding margin and a shorter expected journey. The actual options would depend on the verified stops, active trips and live information at the time of the request.

**What are the expected outcomes?**

|Expected outcome|Description|
|-|-|
|Live transport monitoring|Latest available locations of buses on the selected routes|
|Continuous 3D movement|Route-constrained animation between actual observations|
|Spatial orientation|Better understanding of stops relative to campus buildings and roads|
|Accessible boarding options|Nearby suitable stops and network walking directions|
|Upcoming service information|Arrival predictions, directions, delays and alternatives|
|Bus-catching decision support|Clear time margin for each feasible departure|
|Transparent information|Distinction between observed, estimated, scheduled and stale data|
|Improved mobility|Potential reduction in unnecessary waiting and missed buses|
|Scalability|Possibility of extending the approach to other routes|

The intended result is a practical monitoring and decision-support prototype rather than a system that controls physical buses. Under a strict definition requiring automatic bidirectional control, it may be classified as a digital shadow. This distinction will be discussed with the instructor. Reduced waiting and fewer missed buses are anticipated benefits, not demonstrated results; they would require evaluation with users.

Feasibility and limitations

The main dependency is access to live vehicle and trip observations for lines 1 and 9. Feed coverage, identifiers, licensing, actual update intervals and current routes must be checked before development. Speed limits cannot account for every traffic signal, congestion event or stop. The movement model therefore provides short-term estimates and must not present them as measured positions. Incomplete pedestrian accessibility information may also limit recommendations for users with reduced mobility. The scope will initially remain restricted to two routes and direct journeys. GitHub can host documentation and a static frontend, but a continuously operating Python backend will require separate hosting or a local demonstration.

The references and data sources above are proposed starting points; their current accessibility and project-specific coverage have not been independently tested in this draft.

