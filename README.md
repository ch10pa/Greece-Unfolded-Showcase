# Greece Unfolded

“We have a free weekend in January. Is anything worth the drive?”

**Greece Unfolded** is a map of what to experience in Greece, and when. It’s written in Greek and holds **671 places and events** in all 13 regions, from gorges and hot springs to carnivals, museums and chestnut festivals.

I built it because most travel maps tell you where a place is and leave out the month. A gorge closes for the winter. A lake has its birds in one season and not in the next. Here you can start from the date.

*The site isn’t online yet. The link will go here when it is.*

![The Greece Unfolded homepage: a relief map of Greece beside the words “What to experience in Greece. And when.”, with one menu for the date and one for the kind of experience](images/greece-unfolded.png)

## A weekend in January

Open the map, choose **Πότε** (when) and pick **Ιανουάριος**. Then keep only what is **happening** that month. Out of 671, four remain:

![The map filtered to events in January: four results in Trikala, Drama, Kozani and Kastoria, each with its dates](images/january.png)

The Mill of the Elves in Trikala, Oneiroupoli in Drama and the Momogeri of Kozani all run until 6 January. The Ragoutsaria carnival in Kastoria takes over from the 6th to the 8th. So the first days of the month are the ones to keep free.

If you can only go later, switch to **best season** instead. That gives 107 places. Choose Epirus under **Πού** (where) and you’re down to three: the village of Metsovo, its Averoff Gallery and the Perama Cave.

## Reading the map

- **Numbered circles** group places that are close together. Select one to zoom in.
- **Stickers** show the kind of place: a boot for a walk, a wave for water, a mask for a festival.
- **3D** raises the mountains. Open a place and the map flies there.
- **Search** works in Greek or Latin letters. `limni` finds the lakes.
- **To share a view**, copy the address from your browser. It keeps your filters.

This is the Dragon Lake of Tymfi, above the villages of Zagori:

![The Dragon Lake of Tymfi on the 3D satellite map, with the Pindus mountains around it and a panel with its photograph](images/dragon-lake.png)

## When should I go?

Every place has its own year. For the Samaria Gorge it looks like this:

<p align="center">
  <img src="images/samaria-months.png" width="460" alt="The months of the Samaria Gorge: closed from November to April, best in May, June, September and October, open in July and August" />
</p>

Grey is closed, green is open, gold is the best time. The gorge is open in August too. I’d go in late May or late September.

**Τυπική περίοδος** means “usual period”. The dates come from other years and nobody has confirmed them for this one, so check before you set off.

## What it doesn’t know

I haven’t checked these places in person. Each page lists its sources and the date of the last check.

When something is missing, such as parking or wheelchair access, the page says so. Filters work the same way: ask for step-free places and you won’t get one where access is unknown. Ticket prices and opening hours appear only where an official source states them, so many places don’t have them yet, and every place has a photograph, though 33 show the surrounding area, not the place itself.

## How I built it

The pages are made with **Astro** and **TypeScript**, with **Preact** for the filters. **MapLibre GL JS** draws the map and **three.js** the relief on the homepage. The site has no accounts, cookies or statistics. It’s made to run on **Cloudflare Pages**.

---

An independent project by [@ch10pa](https://github.com/ch10pa). This is the public showcase for Greece Unfolded.

<details>
<summary>Screenshot credits</summary>

**Map.** Satellite imagery: [Sentinel-2 cloudless 2024](https://s2maps.eu) by [EOX IT Services GmbH](https://eox.at) (contains modified Copernicus Sentinel data 2024), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). I changed its colours and shaded it with elevation data. Screenshots that show the map are shared under the same licence. Elevation: [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) by Mapzen. Place names: [OpenFreeMap](https://openfreemap.org/), © [OpenMapTiles](https://openmaptiles.org/), data from [© OpenStreetMap contributors (ODbL)](https://www.openstreetmap.org/copyright).

**Photographs**, from Wikimedia Commons, resized and cropped:

- [The Mill of the Elves](https://commons.wikimedia.org/wiki/File:%CE%9C%CF%8D%CE%BB%CE%BF%CF%82_%CE%9C%CE%B1%CF%84%CF%83%CF%8C%CF%80%CE%BF%CF%85%CE%BB%CE%BF%CF%85_%28%22%CE%9F_%CE%9C%CF%8D%CE%BB%CE%BF%CF%82_%CF%84%CF%89%CE%BD_%CE%9E%CF%89%CF%84%CE%B9%CE%BA%CF%8E%CE%BD%22%29.jpg) by Ελπίδα17, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [Drama in the snow](https://commons.wikimedia.org/wiki/File:%CE%9A%CE%B1%CF%80%CE%BD%CE%B1%CF%80%CE%BF%CE%B8%CE%AE%CE%BA%CE%B7_%CE%A3%CF%80%CE%AF%CF%81%CE%B5%CF%81,_%CE%94%CF%81%CE%AC%CE%BC%CE%B1_%28%CF%84%CE%B7%CE%BD_%CE%B7%CE%BC%CE%AD%CF%81%CE%B1_%CF%84%CF%89%CE%BD_%CE%A6%CF%8E%CF%84%CF%89%CE%BD%29.jpg) by Nikolaos Karampetakis, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [Momogeri](https://commons.wikimedia.org/wiki/File:Collecting_donations_during_traditional_Pontic_Greek_carols.jpg) by Dimitris Esperidis, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [The Dragon Lake of Tymfi](https://commons.wikimedia.org/wiki/File:Wild_beauty_reflections.jpg) by K.kaskanis, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

</details>
