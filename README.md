# TrailMapz

**Real hiking maps for the Garmin Instinct 2X, a watch that has no maps of its own.** Contour lines, trails, roads, water, swamps and cabins, redrawn
for the watch's small black and white screen, with an arrow that shows where you are.

You make the map on your phone and send it to the watch. After that you need neither phone nor internet on the trip.

> **Coming soon.** The app is being tested, and there is nothing to download yet. It will appear under
> [Releases](https://github.com/SkinnyVanilly/trailmap/releases).

<p>
  <img src="images/place.jpg" width="230" alt="Choosing a place: a square on a topographic map">
  <img src="images/route.jpg" width="230" alt="Changing a route: the line is pulled to a new place on the map">
  <img src="images/app.jpg" width="230" alt="The phone app with a finished map">
  <img src="images/watch.png" width="230" alt="The map on the watch, in Garmin's simulator">
  <img src="images/finish.png" width="230" alt="The finish time on the watch, in Garmin's simulator with an example trip">
  <img src="images/next.png" width="230" alt="The next points on the watch, in Garmin's simulator with an example trip">
  <img src="images/profile.png" width="230" alt="The trail profile on the watch, in Garmin's simulator with example numbers">
</p>

## What it does

- **Maps of any place in the world.** Move the map under the square, and that is what the watch gets.
- **Maps along a route.** Open a GPX file, and the route is drawn on the map.
- **Draw or change a route.** Tap out a route on the phone's map, or bend, cut and extend one you have, also in the middle of a trip.
- **Trail profile.** With a GPX route you also see its hills, where you are on them, and how far and how high it is to the next top.
- **Finish time.** When you will be done, with the hills ahead counted in, and a warning if it gets dark before that.
- **Cabins and water.** Points in your GPX file show on the map and the profile, with the distance, climb and arrival time to the next three.
- **Off-route alert.** The watch buzzes when you leave the route, and when you are back on it.
- **Turn around.** One choice in the menu, and the route, profile and finish time are for the way back.
- **Back to start.** An arrow and the distance to where you began, with or without a route.
- **Norgeskart in Norway**, OpenStreetMap everywhere else.
- **Works without internet.** Download a whole country, or a Norwegian county with Norgeskart, to make maps offline.
- **Records your trip** as a hike, run, trail run, walk, ski trip or bike ride, with distance, pace, height, climb, pulse and laps. It is saved to
  Garmin Connect like any other activity.

The watch holds one map at a time. A square of 6 km shows the most detail. Larger ones, up to 48 km, are coarser.

## What you need

- A **Garmin Instinct 2X**. More watches may come later.
- An **Android phone** with Android 8 or newer, and Garmin Connect. It does not work with an iPhone.
- For the first installation: a computer and the watch's USB cable.

## Install

**On the watch**

1. Connect the watch to the computer with the USB cable.
2. Copy `trailmapz.prg` into the folder `GARMIN/Apps` on the watch. A Mac needs a program such as OpenMTP to open the watch.
3. Unplug the watch. **TrailMapz** is now among its activities and apps.

**On the phone**

1. Open `trailmapz.apk` and choose **Install**. Android asks you to allow apps from outside the Play Store.

## Get a map on the watch

1. In TrailMapz on the phone, tap **Choose a place on the map**, **Choose a GPX file** or **Draw a route**, and make the map.
2. Keep Garmin Connect open, with the watch connected.
3. On the watch, open **TrailMapz**, hold **UP** and choose **Get map**.
4. Wait for **All stored**.

## Draw or change a route

Tap **Draw a route** to begin a new one, or **Change the route** for the last one you made a map of.

| Do this | And |
|---|---|
| Tap the map | The route goes on from its end to there, in a straight line. Tap at each bend |
| Hold the line, then pull | It bends to where you let go. Zoom in to bend a smaller piece |
| Drag a dot | It moves |
| Tap the line or a dot | You can choose **Start here** or **End here** to cut the route, or **Remove** a dot |
| **Undo** | Takes back the last change |

Then tap **Make this map**, and choose **Get map** on the watch again. You can do this while recording: the trip goes on, and only the finish time
starts over. The phone needs internet for this, or a downloaded map of the area. Without internet, a changed route may have no trail profile.

The app does not know which ground can be walked. A straight line may cross a cliff or a river, so follow the paths on the map.

## Buttons on the watch

The map follows you, with the arrow in the middle, until you move it yourself.

| Button | On the map | While moving the map | On the number pages |
|---|---|---|---|
| UP / DOWN | Zoom in / out | Move the map | New lap / next page |
| GPS | Start moving the map | Switch between up/down and left/right | Pause / resume |
| BACK | Leave the app, or go to the number pages while recording | Back to the arrow | Back to the map |
| Hold UP | Menu | Menu | Menu |

**Turn around** in the menu turns the route the other way. Use it to go back the way you came, or to walk a route from its end. Choose it again to
turn it back.

To record a trip: hold **UP**, choose **Start**, and pick an activity.

While recording, **BACK** switches between the map and the number pages, and **DOWN** goes to the next page:

| Page | Shows |
|---|---|
| Activity | Time, distance, pace or speed, the clock |
| Trail profile\* | The route's hills. The part you have done is black, and the arrow is you. Above: kilometres and climb left. Below: the way to the next top. Round window: pulse, time, pace or speed |
| Finish\* | The clock when you are done, and the time until then. Below: the same from your last 1, 5 and 10 km and the whole trip, and when it gets dark |
| Next\* | The next three cabins, water points or other points in your GPX file: distance, metres of climb, and when you will be there |
| Height | Height above sea, metres of climb an hour, steepness, total up and down |
| Lap | This lap's time, distance, and pace or speed |
| Pulse | Now, average and highest, cadence, calories, battery |
| To start | An arrow and the distance to where you began, in a straight line |

\* Only with a route, and **Next** only if its GPX file has such points (up to 24). If you walk the route the other way, choose **Turn around**, or
these are wrong.

The finish time counts 100 metres of climb as 1 extra kilometre. It cannot know about breaks you have not taken yet.

## Reading the map

| On the map | Means |
|---|---|
| Thick line | Road |
| Thick dashes or dots | Track or trail |
| Double line | Your route |
| Thin dotted line | Contour line. Every fifth one is a full line |
| Sparse dots | Water |
| Short thin dashes | Swamp |
| Small square | Cabin |
| House, drop or flag | A cabin, water or another point from your GPX file |

## Privacy

There are no accounts, ads or tracking. The services that the maps come from can see your IP address and which area you ask for. Your GPX file stays on
the phone. Your recorded trips go to Garmin Connect, not to us.

## Safety

This is a help, not a replacement for a proper map. Maps can be wrong or out of date, and batteries run out. Bring a paper map and a compass in the
mountains.

## Credits

- Norgeskart: © [Kartverket](https://www.kartverket.no) (CC BY 4.0)
- Maps elsewhere: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL), by way of
  [CompassMaps](https://github.com/SkinnyVanilly/CompassMaps), [Protomaps](https://protomaps.com) and [mapsforge](https://github.com/mapsforge/mapsforge)
- The background map for choosing a place outside Norway: © [OpenTopoMap](https://opentopomap.org) (CC BY-SA), SRTM
- Heights: [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/)
- Place search: Kartverket, [Open-Meteo](https://open-meteo.com) (CC BY 4.0) and [GeoNames](https://www.geonames.org)
- The phone app uses the [mapsforge](https://github.com/mapsforge/mapsforge) library (LGPL v3)

TrailMapz is not made or endorsed by Garmin, Kartverket or OpenStreetMap. Garmin, Instinct and Connect IQ are trademarks of Garmin.
