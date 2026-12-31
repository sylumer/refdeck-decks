---
theme: default
version: 1.0
tags: [chemistry, periodic-table, elements, science, reference]
---

# Periodic Table of Elements

All 118 confirmed elements, laid out in the standard periodic table shape. Hover (or tab to, via keyboard) a cell for a quick preview, or switch to click mode to pin a cell and read its story — who discovered it, when, and what makes it interesting or useful. Click a legend swatch to highlight a whole category.

This card is self-contained HTML/CSS/JS — no network requests, nothing outside this file.

<div id="ptPreview" class="refdeck-pt-preview" aria-live="polite">
  <div id="ptPreviewSymbol" class="refdeck-pt-preview-symbol">?</div>
  <div class="refdeck-pt-preview-text">
    <div id="ptPreviewName" class="refdeck-pt-preview-name">Hover an element</div>
    <div id="ptPreviewMeta" class="refdeck-pt-preview-meta">&nbsp;</div>
    <div id="ptPreviewNote" class="refdeck-pt-preview-note"></div>
  </div>
  <label class="refdeck-pt-mode-toggle">
    <input type="checkbox" id="ptModeToggle" class="refdeck-pt-toggle-input" />
    <span class="refdeck-pt-toggle-row">
      <span class="refdeck-pt-toggle-track"><span class="refdeck-pt-toggle-thumb"></span></span>
      <span class="refdeck-pt-toggle-text-main">Toggle Hover /<br>Click Mode</span>
    </span>
    <span class="refdeck-pt-toggle-text-sub">Click mode pins a cell so the story stays put.</span>
  </label>
</div>

<div id="ptLegend" class="refdeck-pt-legend" role="list"></div>

<div class="refdeck-pt-scroll">
  <div id="ptGrid" class="refdeck-pt-grid" role="list"></div>
</div>

<style>
.refdeck-pt-preview {
  display: flex;
  align-items: center;
  gap: 1em;
  margin: 0.5em 0 0.75em;
  padding: 0.6em;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.08);
  min-height: 84px;
}
.refdeck-pt-preview-symbol {
  width: 72px;
  height: 72px;
  flex-shrink: 0;
  border-radius: 8px;
  background: rgba(127, 127, 127, 0.15);
  border: 1px solid rgba(127, 127, 127, 0.25);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.8em;
  font-weight: 700;
  transition: background-color 0.05s ease;
}
.refdeck-pt-preview-text {
  min-width: 0;
  flex: 1;
}
.refdeck-pt-preview-name {
  font-weight: 600;
  font-size: 1.1em;
}
.refdeck-pt-preview-meta {
  font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  opacity: 0.75;
  font-size: 0.9em;
  line-height: 1.3;
  min-height: 2.6em;
}
.refdeck-pt-preview-note {
  margin-top: 0.35em;
  font-size: 0.92em;
  opacity: 0.9;
  line-height: 1.35;
}
.refdeck-pt-mode-toggle {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 0.35em;
  margin-left: auto;
  padding-left: 1em;
  max-width: 13em;
  font-size: 1em;
  line-height: 1.2;
  cursor: pointer;
  flex-shrink: 0;
  align-self: center;
}
.refdeck-pt-toggle-row {
  display: flex;
  align-items: center;
  gap: 0.5em;
}
.refdeck-pt-toggle-input {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}
.refdeck-pt-toggle-track {
  position: relative;
  width: 36px;
  height: 20px;
  border-radius: 10px;
  background: rgba(127, 127, 127, 0.4);
  flex-shrink: 0;
  transition: background-color 0.15s ease;
}
.refdeck-pt-toggle-thumb {
  position: absolute;
  top: 2px;
  left: 2px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.35);
  transition: transform 0.15s ease;
}
.refdeck-pt-toggle-input:checked + .refdeck-pt-toggle-row .refdeck-pt-toggle-track {
  background: #3b82f6;
}
.refdeck-pt-toggle-input:checked + .refdeck-pt-toggle-row .refdeck-pt-toggle-thumb {
  transform: translateX(16px);
}
.refdeck-pt-toggle-input:focus-visible + .refdeck-pt-toggle-row .refdeck-pt-toggle-track {
  outline: 2px solid rgba(127, 127, 127, 0.6);
  outline-offset: 2px;
}
.refdeck-pt-toggle-text-main {
  opacity: 0.85;
}
.refdeck-pt-toggle-text-sub {
  padding-top: 0.5em;
  opacity: 0.65;
  font-size: 0.9em;
}

.refdeck-pt-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4em;
  margin-bottom: 0.75em;
}
.refdeck-pt-legend-item {
  display: flex;
  align-items: center;
  gap: 0.4em;
  font-size: 0.82em;
  padding: 0.25em 0.55em;
  border-radius: 999px;
  border: 1px solid rgba(127, 127, 127, 0.3);
  background: rgba(127, 127, 127, 0.06);
  cursor: pointer;
}
.refdeck-pt-legend-item:hover,
.refdeck-pt-legend-item:focus-visible {
  background: rgba(127, 127, 127, 0.15);
}
.refdeck-pt-legend-item.active {
  border-color: currentColor;
  background: rgba(127, 127, 127, 0.2);
  font-weight: 600;
}
.refdeck-pt-legend-swatch {
  width: 0.9em;
  height: 0.9em;
  border-radius: 3px;
  flex-shrink: 0;
}

.refdeck-pt-scroll {
  overflow-x: auto;
  padding-bottom: 0.5em;
}
.refdeck-pt-grid {
  display: grid;
  grid-template-columns: repeat(18, minmax(38px, 1fr));
  grid-auto-rows: minmax(38px, auto);
  gap: 3px;
  min-width: 720px;
}
.refdeck-pt-cell {
  border-radius: 4px;
  border: 1px solid rgba(127, 127, 127, 0.25);
  cursor: pointer;
  padding: 2px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  line-height: 1.05;
  font-size: 0.72em;
  transition: transform 0.05s ease, outline 0.05s ease, opacity 0.1s ease;
}
.refdeck-pt-cell:hover,
.refdeck-pt-cell:focus-visible {
  outline: 2px solid rgba(127, 127, 127, 0.6);
  outline-offset: 1px;
  transform: scale(1.12);
  position: relative;
  z-index: 1;
}
.refdeck-pt-cell.dimmed {
  opacity: 0.2;
}
.refdeck-pt-cell-num {
  font-size: 0.7em;
  opacity: 0.75;
  align-self: flex-start;
}
.refdeck-pt-cell-sym {
  font-weight: 700;
  font-size: 1.3em;
}
.refdeck-pt-placeholder {
  border-radius: 4px;
  border: 1px dashed rgba(127, 127, 127, 0.35);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.68em;
  opacity: 0.65;
}
.refdeck-pt-fblock-row {
  margin-top: 10px;
}
</style>

<script>
(function () {
  var CATS = {
    "alkali-metal": { label: "Alkali metal", colour: "#ef4444" },
    "alkaline-earth": { label: "Alkaline earth metal", colour: "#f97316" },
    "transition-metal": { label: "Transition metal", colour: "#eab308" },
    "post-transition-metal": { label: "Post-transition metal", colour: "#22c55e" },
    "metalloid": { label: "Metalloid", colour: "#14b8a6" },
    "reactive-nonmetal": { label: "Reactive nonmetal", colour: "#3b82f6" },
    "halogen": { label: "Halogen", colour: "#6366f1" },
    "noble-gas": { label: "Noble gas", colour: "#a855f7" },
    "lanthanide": { label: "Lanthanide", colour: "#ec4899" },
    "actinide": { label: "Actinide", colour: "#d946ef" }
  };

  // [Z, symbol, name, weight, category, row, col, discovered, note]
  var ELEMENTS = [
    [1,"H","Hydrogen","1.008","reactive-nonmetal",1,1,"Henry Cavendish, 1766","The most abundant element in the universe; used to make ammonia fertiliser and as rocket fuel."],
    [2,"He","Helium","4.0026","noble-gas",1,18,"Janssen & Lockyer, 1868 (spectroscopically); isolated by Ramsay, 1895","Detected in the Sun's spectrum before it was found on Earth; fills balloons and cools MRI magnets."],
    [3,"Li","Lithium","6.94","alkali-metal",2,1,"Johan August Arfwedson, 1817","The lightest metal; now the backbone of rechargeable batteries."],
    [4,"Be","Beryllium","9.0122","alkaline-earth",2,2,"Louis-Nicolas Vauquelin, 1798","Used in aerospace alloys and X-ray windows because it's stiff, light, and transparent to X-rays."],
    [5,"B","Boron","10.81","metalloid",2,13,"Gay-Lussac & Thénard, and Davy, 1808","Key ingredient of borosilicate glass (Pyrex) and laundry detergents."],
    [6,"C","Carbon","12.011","reactive-nonmetal",2,14,"Known since antiquity","The basis of all organic chemistry and life; forms both diamond and graphite."],
    [7,"N","Nitrogen","14.007","reactive-nonmetal",2,15,"Daniel Rutherford, 1772","Makes up about 78% of Earth's atmosphere and every amino acid in your body."],
    [8,"O","Oxygen","15.999","reactive-nonmetal",2,16,"Carl Wilhelm Scheele & Joseph Priestley, 1770s","Essential for respiration and combustion; the third most abundant element in the universe."],
    [9,"F","Fluorine","18.998","halogen",2,17,"Henri Moissan, 1886","The most reactive element known; gives us toothpaste fluoride and Teflon."],
    [10,"Ne","Neon","20.180","noble-gas",2,18,"Ramsay & Travers, 1898","Glows a famous orange-red when electrified in signage tubes."],
    [11,"Na","Sodium","22.990","alkali-metal",3,1,"Humphry Davy, 1807","Reacts violently with water, yet as salt (NaCl) it's essential to your nervous system."],
    [12,"Mg","Magnesium","24.305","alkaline-earth",3,2,"Davy, 1808; isolated by Bussy, 1831","Burns with a brilliant white light, used in fireworks and flares, and in lightweight alloys."],
    [13,"Al","Aluminium","26.982","post-transition-metal",3,13,"Hans Christian Ørsted, 1825","The most abundant metal in Earth's crust; light, cheap, and corrosion resistant once oxidised."],
    [14,"Si","Silicon","28.085","metalloid",3,14,"Jöns Jacob Berzelius, 1824","The backbone of computer chips and glass — and the reason it's called 'Silicon Valley'."],
    [15,"P","Phosphorus","30.974","reactive-nonmetal",3,15,"Hennig Brand, 1669 (isolated from boiled urine)","Glows faintly in the dark from slow oxidation; essential to DNA and ATP."],
    [16,"S","Sulfur","32.06","reactive-nonmetal",3,16,"Known since antiquity","The 'brimstone' of the Bible; used to vulcanise rubber and make sulfuric acid."],
    [17,"Cl","Chlorine","35.45","halogen",3,17,"Carl Wilhelm Scheele, 1774","Disinfects drinking water worldwide; was also weaponised as a poison gas in WWI."],
    [18,"Ar","Argon","39.948","noble-gas",3,18,"Ramsay & Rayleigh, 1894","Makes up about 1% of the atmosphere; fills welding shields and incandescent bulbs."],
    [19,"K","Potassium","39.098","alkali-metal",4,1,"Humphry Davy, 1807","Vital electrolyte in every living cell; symbol K comes from Latin 'kalium'."],
    [20,"Ca","Calcium","40.078","alkaline-earth",4,2,"Humphry Davy, 1808","The main mineral component of bones and teeth."],
    [21,"Sc","Scandium","44.956","transition-metal",4,3,"Lars Fredrik Nilson, 1879","Named for Scandinavia; used in aerospace alloys and baseball bats."],
    [22,"Ti","Titanium","47.867","transition-metal",4,4,"William Gregor, 1791; named by Klaproth","Strong, light, and corrosion resistant — found in jet engines and hip implants."],
    [23,"V","Vanadium","50.942","transition-metal",4,5,"Andrés Manuel del Río, 1801; rediscovered by Sefström, 1830","Strengthens steel alloys; named after the Norse goddess Vanadis."],
    [24,"Cr","Chromium","51.996","transition-metal",4,6,"Louis Nicolas Vauquelin, 1797","Gives rubies and emeralds their colour, and steel its shiny chrome finish."],
    [25,"Mn","Manganese","54.938","transition-metal",4,7,"Johan Gottlieb Gahn, 1774","Essential to modern steelmaking; also used in dry-cell batteries."],
    [26,"Fe","Iron","55.845","transition-metal",4,8,"Known since antiquity","The most-used metal on Earth, and the dominant element of the planet's own core."],
    [27,"Co","Cobalt","58.933","transition-metal",4,9,"Georg Brandt, 1735","Named after 'kobold', a mischievous mine spirit; gives glass and glazes a deep blue."],
    [28,"Ni","Nickel","58.693","transition-metal",4,10,"Axel Fredrik Cronstedt, 1751","Used in coinage and stainless steel; ferromagnetic like iron and cobalt."],
    [29,"Cu","Copper","63.546","transition-metal",4,11,"Known since antiquity","An excellent electrical conductor; oxidises to the green patina on the Statue of Liberty."],
    [30,"Zn","Zinc","65.38","transition-metal",4,12,"Andreas Sigismund Marggraf, 1746 (first isolated)","Coats steel (galvanising) to stop it rusting; also a vital trace nutrient."],
    [31,"Ga","Gallium","69.723","post-transition-metal",4,13,"Paul-Émile Lecoq de Boisbaudran, 1875","Melts in your hand at just under body temperature; its existence was predicted by Mendeleev."],
    [32,"Ge","Germanium","72.630","metalloid",4,14,"Clemens Winkler, 1886","A key early semiconductor; another element Mendeleev predicted before it was found."],
    [33,"As","Arsenic","74.922","metalloid",4,15,"Known since antiquity; isolated by Albertus Magnus, c. 1250","Infamous as a poison, but also used today in semiconductors and LEDs."],
    [34,"Se","Selenium","78.971","reactive-nonmetal",4,16,"Jöns Jacob Berzelius, 1817","Photoconductive — its resistance drops in light, which made it useful in early photocopiers."],
    [35,"Br","Bromine","79.904","halogen",4,17,"Antoine Balard, 1826","The only nonmetal that's liquid at room temperature."],
    [36,"Kr","Krypton","83.798","noble-gas",4,18,"Ramsay & Travers, 1898","Used in bright photographic flash lamps; shares its name with Superman's home planet."],
    [37,"Rb","Rubidium","85.468","alkali-metal",5,1,"Bunsen & Kirchhoff, 1861 (by spectroscopy)","Used in precision atomic clocks."],
    [38,"Sr","Strontium","87.62","alkaline-earth",5,2,"Identified 1790; isolated by Davy, 1808","Gives fireworks their brilliant red colour."],
    [39,"Y","Yttrium","88.906","transition-metal",5,3,"Johan Gadolin, 1794","Named after Ytterby, Sweden; used in LEDs, lasers, and superconductors."],
    [40,"Zr","Zirconium","91.224","transition-metal",5,4,"Martin Heinrich Klaproth, 1789","Highly corrosion resistant, so it's used to clad fuel rods in nuclear reactors."],
    [41,"Nb","Niobium","92.906","transition-metal",5,5,"Charles Hatchett, 1801","Used in superconducting magnets, including those in MRI scanners and the LHC."],
    [42,"Mo","Molybdenum","95.95","transition-metal",5,6,"Carl Wilhelm Scheele, 1778","Strengthens steel even at very high temperatures, useful in engine parts."],
    [43,"Tc","Technetium","98","transition-metal",5,7,"Carlo Perrier & Emilio Segrè, 1937","The first artificially produced element; its isotopes are widely used in medical imaging."],
    [44,"Ru","Ruthenium","101.07","transition-metal",5,8,"Karl Ernst Claus, 1844","Named after Ruthenia (Russia); hardens platinum and palladium alloys."],
    [45,"Rh","Rhodium","102.91","transition-metal",5,9,"William Hyde Wollaston, 1803","Extremely reflective and inert; a key catalyst in catalytic converters."],
    [46,"Pd","Palladium","106.42","transition-metal",5,10,"William Hyde Wollaston, 1802","Can absorb huge volumes of hydrogen gas; another catalytic converter workhorse."],
    [47,"Ag","Silver","107.87","transition-metal",5,11,"Known since antiquity","The best electrical and thermal conductor of any metal."],
    [48,"Cd","Cadmium","112.41","transition-metal",5,12,"Friedrich Stromeyer, 1817","Used in rechargeable nickel-cadmium batteries, though its toxicity limits use today."],
    [49,"In","Indium","114.82","post-transition-metal",5,13,"Ferdinand Reich & Hieronymus Richter, 1863","Coats most modern touchscreens as transparent, conductive indium tin oxide."],
    [50,"Sn","Tin","118.71","post-transition-metal",5,14,"Known since antiquity","Alloyed with copper to make bronze, and still used in solder today."],
    [51,"Sb","Antimony","121.76","metalloid",5,15,"Known since antiquity","Used in flame retardants and, historically, as an ancient cosmetic (kohl)."],
    [52,"Te","Tellurium","127.60","metalloid",5,16,"Franz-Joseph Müller von Reichenstein, 1782","Used in cadmium telluride thin-film solar panels."],
    [53,"I","Iodine","126.90","halogen",5,17,"Bernard Courtois, 1811","Essential to thyroid hormones; sublimes directly into a striking violet vapour."],
    [54,"Xe","Xenon","131.29","noble-gas",5,18,"Ramsay & Travers, 1898","Used in high-intensity discharge lamps and as propellant in ion thrusters."],
    [55,"Cs","Caesium","132.91","alkali-metal",6,1,"Bunsen & Kirchhoff, 1860","Its atomic transition frequency literally defines the SI second."],
    [56,"Ba","Barium","137.33","alkaline-earth",6,2,"Identified 1774; isolated by Davy, 1808","Barium sulfate is swallowed as a contrast agent before certain X-rays."],
    [57,"La","Lanthanum","138.91","lanthanide",9,4,"Carl Gustaf Mosander, 1839","Used in camera lenses and nickel-metal-hydride car batteries."],
    [58,"Ce","Cerium","140.12","lanthanide",9,5,"Berzelius & Hisinger, and Klaproth, 1803","The most abundant rare-earth element; sparks in lighter flints and cleans catalytic converters."],
    [59,"Pr","Praseodymium","140.91","lanthanide",9,6,"Carl Auer von Welsbach, 1885","Colours glass and ceramics a distinctive yellow-green."],
    [60,"Nd","Neodymium","144.24","lanthanide",9,7,"Carl Auer von Welsbach, 1885","Powers the strongest permanent magnets commonly made, used in headphones and hard drives."],
    [61,"Pm","Promethium","145","lanthanide",9,8,"Marinsky, Glendenin & Coryell, 1945","The only lanthanide with no stable isotopes; used in some luminous paints and betavoltaic cells."],
    [62,"Sm","Samarium","150.36","lanthanide",9,9,"Paul-Émile Lecoq de Boisbaudran, 1879","Used in samarium-cobalt magnets and in a radioactive cancer treatment."],
    [63,"Eu","Europium","151.96","lanthanide",9,10,"Eugène-Anatole Demarçay, 1901","The red phosphor behind old CRT and many LED colours; also guards euro banknotes against forgery."],
    [64,"Gd","Gadolinium","157.25","lanthanide",9,11,"Jean Charles Galissard de Marignac, 1880","Used as the contrast agent injected before many MRI scans."],
    [65,"Tb","Terbium","158.93","lanthanide",9,12,"Carl Gustaf Mosander, 1843","Provides the green phosphor in many solid-state and display technologies."],
    [66,"Dy","Dysprosium","162.50","lanthanide",9,13,"Paul-Émile Lecoq de Boisbaudran, 1886","Boosts the heat resistance of the powerful magnets used in wind turbines and EV motors."],
    [67,"Ho","Holmium","164.93","lanthanide",9,14,"Marc Delafontaine & Jacques-Louis Soret, 1878","Has the highest magnetic strength of any naturally occurring element."],
    [68,"Er","Erbium","167.26","lanthanide",9,15,"Carl Gustaf Mosander, 1843","Amplifies signals inside the fibre-optic cables that carry the internet."],
    [69,"Tm","Thulium","168.93","lanthanide",9,16,"Per Teodor Cleve, 1879","One of the rarest and priciest rare earths, used in portable X-ray devices."],
    [70,"Yb","Ytterbium","173.05","lanthanide",9,17,"Jean Charles Galissard de Marignac, 1878","Used in some atomic clocks and as a stress gauge for earthquake research."],
    [71,"Lu","Lutetium","174.97","lanthanide",9,18,"Georges Urbain & Carl Auer von Welsbach, 1907","The hardest and densest lanthanide; used in the detectors inside PET scanners."],
    [72,"Hf","Hafnium","178.49","transition-metal",6,4,"Dirk Coster & George de Hevesy, 1923","Absorbs neutrons well, so it's used in nuclear reactor control rods."],
    [73,"Ta","Tantalum","180.95","transition-metal",6,5,"Anders Gustaf Ekeberg, 1802","Highly corrosion resistant and biocompatible; used in capacitors and surgical implants."],
    [74,"W","Tungsten","183.84","transition-metal",6,6,"Juan José & Fausto Elhuyar, 1783","Has the highest melting point of any metal; lit the world's incandescent bulb filaments."],
    [75,"Re","Rhenium","186.21","transition-metal",6,7,"Noddack, Tacke & Berg, 1925","One of the rarest elements in Earth's crust; strengthens jet engine alloys."],
    [76,"Os","Osmium","190.23","transition-metal",6,8,"Smithson Tennant, 1803","The densest naturally occurring element, nearly twice as dense as lead."],
    [77,"Ir","Iridium","192.22","transition-metal",6,9,"Smithson Tennant, 1803","An unusually iridium-rich layer of rock worldwide is key evidence for the asteroid impact that ended the dinosaurs."],
    [78,"Pt","Platinum","195.08","transition-metal",6,10,"Known to pre-Columbian Americans; described in Europe, 1748","Prized in jewellery and, thanks to its inertness, in catalytic converters."],
    [79,"Au","Gold","196.97","transition-metal",6,11,"Known since antiquity","Famously inert and conductive; almost never corrodes, which is why ancient gold still shines."],
    [80,"Hg","Mercury","200.59","transition-metal",6,12,"Known since antiquity","The only metal that's liquid at room temperature, once used in thermometers."],
    [81,"Tl","Thallium","204.38","post-transition-metal",6,13,"William Crookes, 1861","Historically used as rat poison; extremely toxic and tasteless, earning it the nickname 'inheritance powder'."],
    [82,"Pb","Lead","207.2","post-transition-metal",6,14,"Known since antiquity","Long used in pipes, batteries, and radiation shielding despite its well-known toxicity."],
    [83,"Bi","Bismuth","208.98","post-transition-metal",6,15,"Known in medieval times; distinguished from lead by Geoffroy, 1753","Grows spectacular rainbow, staircase-shaped crystals and is one of the least toxic heavy metals."],
    [84,"Po","Polonium","209","metalloid",6,16,"Marie & Pierre Curie, 1898","Named after Poland, Marie Curie's homeland; intensely radioactive."],
    [85,"At","Astatine","210","halogen",6,17,"Corson, MacKenzie & Segrè, 1940","The rarest naturally occurring element on Earth — less than a gram exists at any moment."],
    [86,"Rn","Radon","222","noble-gas",6,18,"Friedrich Ernst Dorn, 1900","A radioactive gas that can seep into basements and is a leading cause of lung cancer in non-smokers."],
    [87,"Fr","Francium","223","alkali-metal",7,1,"Marguerite Perey, 1939","So rare and short-lived that less than a gram exists in Earth's crust at any given time."],
    [88,"Ra","Radium","226","alkaline-earth",7,2,"Marie & Pierre Curie, 1898","Once painted onto glow-in-the-dark watch dials, leading to the tragic 'Radium Girls' poisonings."],
    [89,"Ac","Actinium","227","actinide",10,4,"André-Louis Debierne, 1899","Glows faintly blue in the dark purely from its own radioactivity."],
    [90,"Th","Thorium","232.04","actinide",10,5,"Jöns Jacob Berzelius, 1829","A potential nuclear fuel, more abundant in Earth's crust than uranium."],
    [91,"Pa","Protactinium","231.04","actinide",10,6,"Fajans & Göhring, 1913; isolated 1927","Extremely rare, radioactive, and one of the hardest actinides to study."],
    [92,"U","Uranium","238.03","actinide",10,7,"Martin Heinrich Klaproth, 1789","Fuels nuclear reactors and weapons; Becquerel's study of its radioactivity launched nuclear physics."],
    [93,"Np","Neptunium","237","actinide",10,8,"McMillan & Abelson, 1940","The first synthetic transuranium element, named after Neptune, the planet beyond Uranus."],
    [94,"Pu","Plutonium","244","actinide",10,9,"Seaborg, McMillan, Kennedy & Wahl, 1940-41","Used in nuclear weapons and in the RTGs that have powered Voyager for decades."],
    [95,"Am","Americium","243","actinide",10,10,"Seaborg et al., 1944","A tiny radioactive source of this element sits inside most household smoke detectors."],
    [96,"Cm","Curium","247","actinide",10,11,"Seaborg, James & Ghiorso, 1944","Named after Marie and Pierre Curie; supplies the alpha particles for the X-ray spectrometers on Mars rovers such as Curiosity."],
    [97,"Bk","Berkelium","247","actinide",10,12,"Thompson, Ghiorso & Seaborg, 1949","Named after Berkeley, California, where it was first made."],
    [98,"Cf","Californium","251","actinide",10,13,"Thompson, Street, Ghiorso & Seaborg, 1950","A powerful neutron source used to start up nuclear reactors and in oil-well logging."],
    [99,"Es","Einsteinium","252","actinide",10,14,"Found in the debris of the first hydrogen bomb test, 1952","Named after Albert Einstein."],
    [100,"Fm","Fermium","257","actinide",10,15,"Found in the same 1952 hydrogen bomb debris","Named after physicist Enrico Fermi."],
    [101,"Md","Mendelevium","258","actinide",10,16,"Ghiorso et al., 1955","Named after Dmitri Mendeleev, creator of the periodic table itself."],
    [102,"No","Nobelium","259","actinide",10,17,"Disputed; confirmed by Dubna/Berkeley teams, 1958-66","Named after Alfred Nobel."],
    [103,"Lr","Lawrencium","266","actinide",10,18,"Ghiorso et al., 1961","Named after Ernest Lawrence, inventor of the cyclotron."],
    [104,"Rf","Rutherfordium","267","transition-metal",7,4,"Dubna & Berkeley teams, 1964/1969","Named after Ernest Rutherford; a synthetic, superheavy element made atom by atom."],
    [105,"Db","Dubnium","268","transition-metal",7,5,"Dubna & Berkeley teams, 1968","Named after Dubna, Russia, home of the Joint Institute for Nuclear Research."],
    [106,"Sg","Seaborgium","269","transition-metal",7,6,"Berkeley, 1974","Named after Glenn Seaborg — at the time, the only element named after a living person."],
    [107,"Bh","Bohrium","270","transition-metal",7,7,"GSI Darmstadt, 1981","Named after physicist Niels Bohr."],
    [108,"Hs","Hassium","269","transition-metal",7,8,"GSI Darmstadt, 1984","Named after Hesse, the German state where it was discovered."],
    [109,"Mt","Meitnerium","278","transition-metal",7,9,"GSI Darmstadt, 1982","Named after Lise Meitner, who helped explain nuclear fission."],
    [110,"Ds","Darmstadtium","281","transition-metal",7,10,"GSI Darmstadt, 1994","Named after Darmstadt, Germany, home of the lab that made it."],
    [111,"Rg","Roentgenium","282","transition-metal",7,11,"GSI Darmstadt, 1994","Named after Wilhelm Röntgen, discoverer of X-rays."],
    [112,"Cn","Copernicium","285","transition-metal",7,12,"GSI Darmstadt, 1996","Named after astronomer Nicolaus Copernicus."],
    [113,"Nh","Nihonium","286","post-transition-metal",7,13,"RIKEN, Japan, 2004","The first element discovered in Japan, and named after it — Nihon is Japanese for 'Japan'."],
    [114,"Fl","Flerovium","289","post-transition-metal",7,14,"Dubna, 1998","Named after the Flerov Laboratory of Nuclear Reactions."],
    [115,"Mc","Moscovium","290","post-transition-metal",7,15,"Dubna & Livermore, 2003","Named after the Moscow Oblast, Russia."],
    [116,"Lv","Livermorium","293","post-transition-metal",7,16,"Dubna & Livermore, 2000","Named after Lawrence Livermore National Laboratory."],
    [117,"Ts","Tennessine","294","halogen",7,17,"Oak Ridge, Dubna & Vanderbilt, 2010","Named after Tennessee, USA, home to several of the labs that made it."],
    [118,"Og","Oganesson","294","noble-gas",7,18,"Dubna & Livermore, 2002","Named after physicist Yuri Oganessian; the heaviest element discovered so far."]
  ];

  var PLACEHOLDERS = [
    { row: 6, col: 3, label: "57–71" },
    { row: 7, col: 3, label: "89–103" }
  ];

  var grid = document.getElementById("ptGrid");
  var legend = document.getElementById("ptLegend");
  var previewSymbol = document.getElementById("ptPreviewSymbol");
  var previewName = document.getElementById("ptPreviewName");
  var previewMeta = document.getElementById("ptPreviewMeta");
  var previewNote = document.getElementById("ptPreviewNote");
  var modeToggle = document.getElementById("ptModeToggle");

  var clickMode = false;
  var current = null;
  var activeCategory = null;
  var cellsByCategory = {};

  function placeholderText() {
    return clickMode ? "Click an element" : "Hover an element";
  }

  function show(el) {
    current = el;
    previewSymbol.textContent = el[1];
    previewSymbol.style.backgroundColor = CATS[el[4]].colour + "33";
    previewSymbol.style.borderColor = CATS[el[4]].colour;
    previewName.textContent = el[2] + " (" + el[0] + ")";
    previewMeta.textContent = "Atomic weight " + el[3] + " · " + CATS[el[4]].label;
    previewNote.textContent = noteText(el);
  }

  modeToggle.addEventListener("change", function () {
    clickMode = modeToggle.checked;
    if (!current) {
      previewName.textContent = placeholderText();
    }
  });

  function noteText(el) {
    return "Discovered: " + el[7] + ". " + el[8];
  }

  // Reserve enough height for the longest discovery/narrative note so switching
  // between short and long entries never shifts the table below.
  function reserveNoteHeight() {
    var measurer = document.createElement("div");
    measurer.className = "refdeck-pt-preview-note";
    measurer.style.position = "absolute";
    measurer.style.visibility = "hidden";
    measurer.style.pointerEvents = "none";
    measurer.style.left = "-9999px";
    measurer.style.top = "0";
    measurer.style.minHeight = "0";
    measurer.style.width = previewNote.clientWidth + "px";
    document.body.appendChild(measurer);
    var max = 0;
    ELEMENTS.forEach(function (el) {
      measurer.textContent = noteText(el);
      if (measurer.scrollHeight > max) max = measurer.scrollHeight;
    });
    document.body.removeChild(measurer);
    previewNote.style.minHeight = max + "px";
  }

  // Legend
  Object.keys(CATS).forEach(function (key) {
    var cat = CATS[key];
    cellsByCategory[key] = [];
    var item = document.createElement("button");
    item.type = "button";
    item.className = "refdeck-pt-legend-item";
    item.style.color = cat.colour;
    item.setAttribute("role", "listitem");
    item.innerHTML = '<span class="refdeck-pt-legend-swatch" style="background:' + cat.colour + '"></span>' + cat.label;
    item.addEventListener("click", function () {
      if (activeCategory === key) {
        activeCategory = null;
        item.classList.remove("active");
        document.querySelectorAll(".refdeck-pt-legend-item").forEach(function (n) { n.classList.remove("active"); });
        document.querySelectorAll(".refdeck-pt-cell").forEach(function (n) { n.classList.remove("dimmed"); });
      } else {
        activeCategory = key;
        document.querySelectorAll(".refdeck-pt-legend-item").forEach(function (n) { n.classList.remove("active"); });
        item.classList.add("active");
        document.querySelectorAll(".refdeck-pt-cell").forEach(function (n) {
          n.classList.toggle("dimmed", n.dataset.category !== key);
        });
      }
    });
    legend.appendChild(item);
  });

  // Grid cells
  ELEMENTS.forEach(function (el) {
    var cat = CATS[el[4]];
    var btn = document.createElement("button");
    btn.type = "button";
    btn.className = "refdeck-pt-cell";
    if (el[5] === 9 || el[5] === 10) btn.classList.add("refdeck-pt-fblock-row");
    btn.style.gridRow = el[5];
    btn.style.gridColumn = el[6];
    btn.style.backgroundColor = cat.colour + "33";
    btn.style.borderColor = cat.colour;
    btn.dataset.category = el[4];
    btn.setAttribute("role", "listitem");
    btn.setAttribute("aria-label", el[2] + ", atomic number " + el[0]);
    btn.title = el[2] + " (" + el[1] + ") — " + el[0];
    btn.innerHTML =
      '<span class="refdeck-pt-cell-num">' + el[0] + '</span>' +
      '<span class="refdeck-pt-cell-sym">' + el[1] + '</span>';
    btn.addEventListener("mouseenter", function () { if (!clickMode) show(el); });
    btn.addEventListener("focus", function () { if (!clickMode) show(el); });
    btn.addEventListener("click", function () { if (clickMode) show(el); });
    grid.appendChild(btn);
    cellsByCategory[el[4]].push(btn);
  });

  // Lanthanide / actinide placeholders in the main body
  PLACEHOLDERS.forEach(function (ph) {
    var div = document.createElement("div");
    div.className = "refdeck-pt-placeholder";
    div.style.gridRow = ph.row;
    div.style.gridColumn = ph.col;
    div.textContent = ph.label;
    grid.appendChild(div);
  });

  reserveNoteHeight();
  var resizeTimer;
  window.addEventListener("resize", function () {
    clearTimeout(resizeTimer);
    resizeTimer = setTimeout(reserveNoteHeight, 150);
  });
})();
</script>

## Notes

- Atomic weights are standard values (mixture of naturally occurring isotopes); for elements with no stable isotope the mass number of the most stable known isotope is shown instead.
- Element 57 (lanthanum) through 71 (lutetium) are the lanthanides; 89 (actinium) through 103 (lawrencium) are the actinides. Both rows are pulled out below the main table purely to keep it a sane width — chemically they sit right after barium and radium respectively, where the "57–71" / "89–103" placeholders mark their true position.
- Elements from 95 onwards are synthetic. Those up to fermium (100) can be made in nuclear reactors, americium by the kilogram; from mendelevium (101) upwards they are made a few atoms at a time in particle accelerators. Several, including the newest ones (113–118), were only confirmed within the last two decades.
- Category boundaries (metalloid vs. post-transition metal, etc.) follow common convention but aren't universally agreed — a few elements are classified differently across textbooks.
