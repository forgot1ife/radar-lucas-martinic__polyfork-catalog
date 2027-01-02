# Polyfork: free low-poly 3D models

**5,608 free low-poly 3D models and 68 themed kits** for three.js, games and the web. GLB or ES module, no account, no key.

[Browse on polyfork.dev](https://polyfork.dev/assets) · [Kits](#kits) · [By type](#browse-by-type) · [catalog.json](catalog.json)

<a href="https://polyfork.dev/asset/pop-top-camper-van-62a322"><img src="https://polyfork.dev/files/pop-top-camper-van-62a322/renders/hero.png?v=1793376536" width="320" alt="Pop-Top Camper Van, a free low-poly 3D model"></a>

## A model is a program

Load a Polyfork model as a mesh, or import it as code and change it with knobs. This page runs as it is: save it as `van.html` and open it.

```html
<!doctype html>
<body style="margin:0">
<script type="importmap">
{ "imports": {
  "three": "https://unpkg.com/three@0.180.0/build/three.module.js",
  "three/addons/": "https://unpkg.com/three@0.180.0/examples/jsm/"
} }
</script>
<script type="module">
  import * as THREE from 'three';
  import { createAsset } from 'https://polyfork.dev/cdn/pop-top-camper-van-62a322.mjs';

  const scene = new THREE.Scene();
  scene.background = new THREE.Color('#e9edf3');
  scene.add(new THREE.HemisphereLight('#ffffff', '#8a94a6', 3));

  const camera = new THREE.PerspectiveCamera(35, innerWidth / innerHeight, 0.1, 100);
  camera.position.set(6, 3.5, 7);
  camera.lookAt(0, 1, 0);

  const renderer = new THREE.WebGLRenderer({ antialias: true });
  renderer.setSize(innerWidth, innerHeight);
  document.body.append(renderer.domElement);

  // Every knob is an argument. Try roof: 1, colorway: 'sunflower', season: 'summer'.
  scene.add(createAsset({ colorway: 'tomato', roof: 0, season: 'winter' }));

  renderer.render(scene, camera);
</script>
```

Want a plain mesh? Every model is also a glTF 2.0 file, for three.js, Unity, Godot, Blender or anything else that reads GLB:

```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('https://polyfork.dev/cdn/pop-top-camper-van-62a322.glb');
scene.add(gltf.scene);
```

From a terminal, one command puts a model in your project, no install:

```sh
npx polyfork add pop-top-camper-van-62a322
```

Each model's page on polyfork.dev lists its knobs and has FBX, USD and OBJ too. Using Unity? There is a [connector](https://github.com/lucas-martinic/polyfork-unity-connector).

## Kits

Every kit is a themed set of parts on one palette and one scale, so everything you combine belongs to the same world.

<table>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/3d-ui-kit-5635f7.md"><img src="covers/3d-ui-kit-5635f7.jpg" alt="3D UI kit low-poly 3D kit"><br><strong>3D UI kit</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/airport-43b137.md"><img src="covers/airport-43b137.jpg" alt="Airport low-poly 3D kit"><br><strong>Airport</strong></a><br><sub>102 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/alpine-and-snow-092f66.md"><img src="covers/alpine-and-snow-092f66.jpg" alt="Alpine and Snow low-poly 3D kit"><br><strong>Alpine and Snow</strong></a><br><sub>59 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/ancient-egypt-3a3a52.md"><img src="covers/ancient-egypt-3a3a52.jpg" alt="Ancient Egypt low-poly 3D kit"><br><strong>Ancient Egypt</strong></a><br><sub>75 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/campground-lake-ad32b0.md"><img src="covers/campground-lake-ad32b0.jpg" alt="Campground &amp; Lake low-poly 3D kit"><br><strong>Campground &amp; Lake</strong></a><br><sub>62 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/chile-fiestas-patrias-87e847.md"><img src="covers/chile-fiestas-patrias-87e847.jpg" alt="Chile: Fiestas Patrias low-poly 3D kit"><br><strong>Chile: Fiestas Patrias</strong></a><br><sub>63 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/christmas-village-fbc27a.md"><img src="covers/christmas-village-fbc27a.jpg" alt="Christmas Village low-poly 3D kit"><br><strong>Christmas Village</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/chrome-arcology-transit-kit-87a0e1.md"><img src="covers/chrome-arcology-transit-kit-87a0e1.jpg" alt="Chrome Arcology Transit kit low-poly 3D kit"><br><strong>Chrome Arcology Transit kit</strong></a><br><sub>60 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/chronos-hearth-kit-4827fd.md"><img src="covers/chronos-hearth-kit-4827fd.jpg" alt="Chronos Hearth kit low-poly 3D kit"><br><strong>Chronos Hearth kit</strong></a><br><sub>61 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/clockwork-hand-adornments-kit-3aeccc.md"><img src="covers/clockwork-hand-adornments-kit-3aeccc.jpg" alt="Clockwork Hand Adornments kit low-poly 3D kit"><br><strong>Clockwork Hand Adornments kit</strong></a><br><sub>50 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/coast-and-boardwalk-d883fd.md"><img src="covers/coast-and-boardwalk-d883fd.jpg" alt="Coast and Boardwalk low-poly 3D kit"><br><strong>Coast and Boardwalk</strong></a><br><sub>62 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/construction-site-9e40b0.md"><img src="covers/construction-site-9e40b0.jpg" alt="Construction Site low-poly 3D kit"><br><strong>Construction Site</strong></a><br><sub>62 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-amsterdam-fb8772.md"><strong>Contemporary Amsterdam</strong></a><br><sub>48 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-beijing-1ae8e5.md"><img src="covers/contemporary-beijing-1ae8e5.jpg" alt="Contemporary Beijing low-poly 3D kit"><br><strong>Contemporary Beijing</strong></a><br><sub>25 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-berlin-7c2ad1.md"><img src="covers/contemporary-berlin-7c2ad1.jpg" alt="Contemporary Berlin low-poly 3D kit"><br><strong>Contemporary Berlin</strong></a><br><sub>66 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-paris-02fd39.md"><strong>Contemporary Paris</strong></a><br><sub>52 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-san-francisco-1146ba.md"><img src="covers/contemporary-san-francisco-1146ba.jpg" alt="Contemporary San Francisco low-poly 3D kit"><br><strong>Contemporary San Francisco</strong></a><br><sub>32 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-santiago-de-chile-b5eb99.md"><img src="covers/contemporary-santiago-de-chile-b5eb99.jpg" alt="Contemporary Santiago de Chile low-poly 3D kit"><br><strong>Contemporary Santiago de Chile</strong></a><br><sub>119 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-shanghai-7f0da9.md"><img src="covers/contemporary-shanghai-7f0da9.jpg" alt="Contemporary Shanghai low-poly 3D kit"><br><strong>Contemporary Shanghai</strong></a><br><sub>39 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-s-o-paulo-bbf81b.md"><img src="covers/contemporary-s-o-paulo-bbf81b.jpg" alt="Contemporary São Paulo low-poly 3D kit"><br><strong>Contemporary São Paulo</strong></a><br><sub>33 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-tokyo-downtown-da1b75.md"><img src="covers/contemporary-tokyo-downtown-da1b75.jpg" alt="Contemporary Tokyo Downtown low-poly 3D kit"><br><strong>Contemporary Tokyo Downtown</strong></a><br><sub>114 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/contemporary-saka-61a120.md"><img src="covers/contemporary-saka-61a120.jpg" alt="Contemporary Ōsaka low-poly 3D kit"><br><strong>Contemporary Ōsaka</strong></a><br><sub>28 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/coral-reef-a7128a.md"><img src="covers/coral-reef-a7128a.jpg" alt="Coral Reef low-poly 3D kit"><br><strong>Coral Reef</strong></a><br><sub>53 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/countryside-railway-9b4c57.md"><img src="covers/countryside-railway-9b4c57.jpg" alt="Countryside Railway low-poly 3D kit"><br><strong>Countryside Railway</strong></a><br><sub>103 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/cozy-farm-cc979f.md"><img src="covers/cozy-farm-cc979f.jpg" alt="Cozy Farm low-poly 3D kit"><br><strong>Cozy Farm</strong></a><br><sub>60 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/dragons-lair-dark-dragon-782570.md"><img src="covers/dragons-lair-dark-dragon-782570.jpg" alt="Dragons Lair low-poly 3D kit"><br><strong>Dragons Lair</strong></a><br><sub>62 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/dungeon-crypt-c27d93.md"><img src="covers/dungeon-crypt-c27d93.jpg" alt="Dungeon &amp; Crypt low-poly 3D kit"><br><strong>Dungeon &amp; Crypt</strong></a><br><sub>69 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/dia-de-muertos-f2f8f8.md"><img src="covers/dia-de-muertos-f2f8f8.jpg" alt="Día de Muertos kit low-poly 3D kit"><br><strong>Día de Muertos kit</strong></a><br><sub>62 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/easter-island-rapa-nui-368e86.md"><img src="covers/easter-island-rapa-nui-368e86.jpg" alt="Easter Island (Rapa Nui) low-poly 3D kit"><br><strong>Easter Island (Rapa Nui)</strong></a><br><sub>62 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/emerald-gilded-runes-kit-abfc30.md"><img src="covers/emerald-gilded-runes-kit-abfc30.jpg" alt="Emerald Gilded Runes kit low-poly 3D kit"><br><strong>Emerald Gilded Runes kit</strong></a><br><sub>60 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/frontier-town-a0085b.md"><img src="covers/frontier-town-a0085b.jpg" alt="Frontier Town low-poly 3D kit"><br><strong>Frontier Town</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/generic-world-city-and-8242ad.md"><img src="covers/generic-world-city-and-8242ad.jpg" alt="Generic World City and Countryside low-poly 3D kit"><br><strong>Generic World City and Countryside</strong></a><br><sub>93 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/grimlight-denizens-kit-a6dc02.md"><img src="covers/grimlight-denizens-kit-a6dc02.jpg" alt="Grimlight Denizens kit low-poly 3D kit"><br><strong>Grimlight Denizens kit</strong></a><br><sub>63 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/halloween-night-46ade4.md"><img src="covers/halloween-night-46ade4.jpg" alt="Halloween Night low-poly 3D kit"><br><strong>Halloween Night</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/hollywood-golden-age-backlot-5cd700.md"><img src="covers/hollywood-golden-age-backlot-5cd700.jpg" alt="Hollywood Backlot 1960s-70s low-poly 3D kit"><br><strong>Hollywood Backlot 1960s-70s</strong></a><br><sub>80 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/hospital-kit-2ebfcb.md"><img src="covers/hospital-kit-2ebfcb.jpg" alt="Hospital kit low-poly 3D kit"><br><strong>Hospital kit</strong></a><br><sub>54 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/casino-3dd029.md"><img src="covers/casino-3dd029.jpg" alt="Hotel Casino kit low-poly 3D kit"><br><strong>Hotel Casino kit</strong></a><br><sub>122 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/warehouse-and-logistics-activity-f7e79d.md"><img src="covers/warehouse-and-logistics-activity-f7e79d.jpg" alt="Industrial Freight Yard low-poly 3D kit"><br><strong>Industrial Freight Yard</strong></a><br><sub>63 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/japanese-suburban-city-street-baa482.md"><img src="covers/japanese-suburban-city-street-baa482.jpg" alt="Little Tokyo kit low-poly 3D kit"><br><strong>Little Tokyo kit</strong></a><br><sub>57 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/loot-lode-kit-63191e.md"><img src="covers/loot-lode-kit-63191e.jpg" alt="Loot &amp; Lode kit low-poly 3D kit"><br><strong>Loot &amp; Lode kit</strong></a><br><sub>67 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/medieval-village-kit-ca0b43.md"><img src="covers/medieval-village-kit-ca0b43.jpg" alt="Medieval Village Kit low-poly 3D kit"><br><strong>Medieval Village Kit</strong></a><br><sub>60 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/mediterranean-island-village-4ac936.md"><img src="covers/mediterranean-island-village-4ac936.jpg" alt="Mediterranean Island Village low-poly 3D kit"><br><strong>Mediterranean Island Village</strong></a><br><sub>60 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/create-a-60-asset-7641fe.md"><img src="covers/create-a-60-asset-7641fe.jpg" alt="Mind&#039;s Canvas low-poly 3D kit"><br><strong>Mind&#039;s Canvas</strong></a><br><sub>75 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/modern-restaurant-cafe-01ea4c.md"><img src="covers/modern-restaurant-cafe-01ea4c.jpg" alt="Modern Restaurant Cafe kit low-poly 3D kit"><br><strong>Modern Restaurant Cafe kit</strong></a><br><sub>59 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/the-ultimate-rpg-character-a066e1.md"><img src="covers/the-ultimate-rpg-character-a066e1.jpg" alt="Mythic Character Vault low-poly 3D kit"><br><strong>Mythic Character Vault</strong></a><br><sub>68 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/myths-of-olympus-d03622.md"><img src="covers/myths-of-olympus-d03622.jpg" alt="Myths of Olympus low-poly 3D kit"><br><strong>Myths of Olympus</strong></a><br><sub>76 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/nature-forest-kit-f29d6a.md"><img src="covers/nature-forest-kit-f29d6a.jpg" alt="Nature &amp; Forest Kit low-poly 3D kit"><br><strong>Nature &amp; Forest Kit</strong></a><br><sub>59 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/neighborhood-pathways-kit-a992cf.md"><img src="covers/neighborhood-pathways-kit-a992cf.jpg" alt="Neighborhood Pathways kit low-poly 3D kit"><br><strong>Neighborhood Pathways kit</strong></a><br><sub>61 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/nyc-city-kit-fbca88.md"><img src="covers/nyc-city-kit-fbca88.jpg" alt="New York City Kit low-poly 3D kit"><br><strong>New York City Kit</strong></a><br><sub>109 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/office-794453.md"><img src="covers/office-794453.jpg" alt="Office low-poly 3D kit"><br><strong>Office</strong></a><br><sub>60 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/office-reefscape-kit-1afd7c.md"><img src="covers/office-reefscape-kit-1afd7c.jpg" alt="Office Reefscape kit low-poly 3D kit"><br><strong>Office Reefscape kit</strong></a><br><sub>60 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/open-plan-b2ebd3.md"><img src="covers/open-plan-b2ebd3.jpg" alt="Open Plan low-poly 3D kit"><br><strong>Open Plan</strong></a><br><sub>63 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/pirate-cove-2ebea4.md"><img src="covers/pirate-cove-2ebea4.jpg" alt="Pirate Cove kit low-poly 3D kit"><br><strong>Pirate Cove kit</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/prehistoric-valley-8638dc.md"><img src="covers/prehistoric-valley-8638dc.jpg" alt="Prehistoric Valley low-poly 3D kit"><br><strong>Prehistoric Valley</strong></a><br><sub>62 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/primal-future-armory-kit-d7c368.md"><img src="covers/primal-future-armory-kit-d7c368.jpg" alt="Primal Future Armory kit low-poly 3D kit"><br><strong>Primal Future Armory kit</strong></a><br><sub>60 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/research-lab-9b9b5d.md"><img src="covers/research-lab-9b9b5d.jpg" alt="Research Lab low-poly 3D kit"><br><strong>Research Lab</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/racing-cars-kit-660d53.md"><img src="covers/racing-cars-kit-660d53.jpg" alt="Retro Cars Kit low-poly 3D kit"><br><strong>Retro Cars Kit</strong></a><br><sub>29 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/roadside-americana-50d40c.md"><img src="covers/roadside-americana-50d40c.jpg" alt="Roadside Americana low-poly 3D kit"><br><strong>Roadside Americana</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/skatepark-0922a9.md"><img src="covers/skatepark-0922a9.jpg" alt="Skatepark kit low-poly 3D kit"><br><strong>Skatepark kit</strong></a><br><sub>59 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/salvage-commons-d0be9f.md"><img src="covers/salvage-commons-d0be9f.jpg" alt="Sky Town low-poly 3D kit"><br><strong>Sky Town</strong></a><br><sub>62 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/space-base-kit-cf65de.md"><img src="covers/space-base-kit-cf65de.jpg" alt="Space Base Kit low-poly 3D kit"><br><strong>Space Base Kit</strong></a><br><sub>60 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/spaceship-wars-kit-234642.md"><img src="covers/spaceship-wars-kit-234642.jpg" alt="Spaceship Wars Kit low-poly 3D kit"><br><strong>Spaceship Wars Kit</strong></a><br><sub>29 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/stadium-5db167.md"><img src="covers/stadium-5db167.jpg" alt="Stadium low-poly 3D kit"><br><strong>Stadium</strong></a><br><sub>71 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/this-is-a-whimsical-dd1bde.md"><img src="covers/this-is-a-whimsical-dd1bde.jpg" alt="Storybook Sandbox low-poly 3D kit"><br><strong>Storybook Sandbox</strong></a><br><sub>62 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/symphony-stagecraft-kit-bf2de0.md"><img src="covers/symphony-stagecraft-kit-bf2de0.jpg" alt="Symphony Stagecraft kit low-poly 3D kit"><br><strong>Symphony Stagecraft kit</strong></a><br><sub>64 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/three-kingdoms-settlements-a-1e817b.md"><img src="covers/three-kingdoms-settlements-a-1e817b.jpg" alt="Three Kingdoms Settlements low-poly 3D kit"><br><strong>Three Kingdoms Settlements</strong></a><br><sub>68 parts</sub></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="kits/university-959b66.md"><img src="covers/university-959b66.jpg" alt="University low-poly 3D kit"><br><strong>University</strong></a><br><sub>61 parts</sub></td>
<td align="center" valign="top" width="33%"><a href="kits/warlord-horsemen-kit-ea3863.md"><img src="covers/warlord-horsemen-kit-ea3863.jpg" alt="Warlord Horsemen kit low-poly 3D kit"><br><strong>Warlord Horsemen kit</strong></a><br><sub>56 parts</sub></td>
</tr>
</table>

### In production

- [Botanical Conservatory](kits/a-60-part-kit-c045f5.md), 73 parts so far
- [Contemporary Barcelona](kits/contemporary-barcelona-ec216b.md), 25 parts so far
- [Contemporary Buenos Aires](kits/contemporary-buenos-aires-a3fd94.md), 31 parts so far
- [Contemporary Cairo](kits/contemporary-cairo-b5a9ca.md), 34 parts so far
- [Contemporary Chicago](kits/contemporary-chicago-3ba725.md), 16 parts so far
- [Contemporary Dubai](kits/contemporary-dubai-d5a60f.md), 18 parts so far
- [Contemporary Hong Kong](kits/contemporary-hong-kong-ad97bd.md), 51 parts so far
- [Contemporary Istanbul](kits/contemporary-istanbul-766f55.md), 26 parts so far
- [Contemporary Kyoto](kits/contemporary-kyoto-64a86d.md), 31 parts so far
- [Contemporary London](kits/contemporary-london-5c15df.md), 48 parts so far
- [Contemporary Los Angeles](kits/contemporary-los-angeles-a06328.md), 29 parts so far
- [Contemporary Manila](kits/contemporary-manila-7e7aeb.md), 24 parts so far
- [Contemporary Mexico City](kits/contemporary-mexico-city-e2036c.md), 33 parts so far
- [Contemporary Moscow](kits/contemporary-moscow-e6c35d.md), 34 parts so far
- [Contemporary Mumbai](kits/contemporary-mumbai-429542.md), 28 parts so far
- [Contemporary Rio de Janeiro](kits/contemporary-rio-de-janeiro-c0a07f.md), 22 parts so far
- [Contemporary Rome](kits/contemporary-rome-1dd6be.md), 39 parts so far
- [Contemporary Seoul](kits/contemporary-seoul-4e9b1b.md), 33 parts so far
- [Contemporary Singapore](kits/contemporary-singapore-da04b0.md), 15 parts so far
- [Contemporary Sydney](kits/contemporary-sydney-b1be7f.md), 36 parts so far
- [Emerald Jungle Haven](kits/tropical-rainforest-fishing-village-c19874.md), 75 parts so far
- [Forward Operating Base](kits/i-want-military-base-841f99.md), 6 parts so far
- [Insect World kit](kits/insect-world-e44b9f.md), 59 parts so far
- [Medieval Japan](kits/medieval-japan-cb01ad.md), 60 parts so far
- [Mythic Menagerie](kits/create-a-60-asset-eef19e.md), 76 parts so far
- [School](kits/school-456eda.md), 63 parts so far
- [Sunken Lumina City](kits/ruined-underwater-city-of-cf61d6.md), 69 parts so far
- [World War II kit](kits/world-war-ii-ba2289.md), 59 parts so far

## Browse by type

| Type | Models |
|---|--:|
| [Characters](models/characters.md) | 19 |
| [Animals](models/animals.md) | 681 |
| [Buildings](models/buildings.md) | 1,306 |
| [Vehicles](models/vehicles.md) | 406 |
| [Props](models/props.md) | 3,095 |
| [Terrain](models/terrain.md) | 51 |
| [Attachments](models/attachments.md) | 48 |
| [Hands](models/hands.md) | 2 |

Looking for something specific? Search [polyfork.dev/assets](https://polyfork.dev/assets), or ask for a model that is not here yet on the [requests board](https://polyfork.dev/requests).

## For tools and agents

From a shell, the [CLI](https://www.npmjs.com/package/polyfork) searches and fetches one model at a time: `npx polyfork search <words>`, then `npx polyfork add <id>`, with `--json` for structured output. [`catalog.json`](catalog.json) lists every model with its links, and the [API](https://polyfork.dev/llms.txt) needs no key for free models.

## What is in this repository

An index: names, links and small kit covers. **There are no model files here**, they stay on polyfork.dev, so a link always gets the latest version of a model. The list is generated from the live catalogue.

## Licence

Free models can be used in personal and commercial projects, changed however you like, and need no attribution. Their mesh files (GLB, FBX, USD, OBJ) are also [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): share or re-host them as long as each keeps its credit line, which every model's page gives. The `.mjs` source and the HD editions are not CC BY. The [full terms](https://polyfork.dev/licensing) apply, and [LICENSE.md](LICENSE.md) covers this index.
