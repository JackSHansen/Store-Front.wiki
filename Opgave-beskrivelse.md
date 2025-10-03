I denne opgave skal du designe og udvikle en webshop (storefront) baseret på et eksternt produkt-API. Du har én uge til at producere en funktionel og responsiv løsning, der henter og viser produkter dynamisk.

Projektet kombinerer design og udvikling og skal demonstrere din evne til at arbejde med:

Figma til wireframes, prototyper og flowcharts
GitHub til versionsstyring, dokumentation og opgavestyring
HTML5, JavaScript (moduler) og SCSS til frontend-udvikling
Du skal selv strukturere dit projekt og dokumentere dine valg og processer undervejs. Det betyder, at du både skal planlægge, designe, kode og dokumentere din løsning.

  

Repository
For at sikre god struktur og dokumentation i dit projekt skal dit GitHub-repo indeholde følgende:

Wiki
En Wiki-sektion med:
Kodedokumentation: Beskrivelse af din modulstruktur (JavaScript og SCSS)
Link til dine Figma-filer:
Wireframes og design
Flowcharts fra FigJam
Issues
Opret GitHub Issues for dine opgaver og funktioner
Brug dem til at planlægge og dokumentere dit arbejde
Eksempler: “Opsætning af API-modul”, “Design af produktkort”, “Responsivt layout”
Husk max 3 opgaver i et issue.
Project Board
Opret et GitHub Project med et Kanban board
Kolonner: To Do, In Progress, Done
Tilknyt dine issues til boardet
Brug det til at holde styr på fremdrift og opgaver
Kode
Din source code skal være inkluderet i repoet:
HTML5-struktur
JavaScript-moduler (ES Modules)
SCSS-filer med partials, mixins og variabler



  

Wireframing og prototype
Du skal designe en visuel struktur af din webshop, før du koder den. Det gør du ved at lave wireframes og en interaktiv prototype i Figma.

Wireframe-krav
Du skal designe følgende skærme:

1. Forside (Home)
Header med logo, navn, søgefelt og indkøbskurv
Navigation med hovedkategorier og dropdowns til underkategorier
Main-sektion med 3 produktkort (tilfældige produkter)
Footer med kontaktinfo og links
2. Kategori-visning
Produkter fra valgt underkategori vises som kort
Samme header og footer som på forsiden
3. Produktdetalje-visning
Viser alle detaljer om ét produkt
“Køb nu”-knap
Samme header og footer
4. Indkøbskurv-visning
Liste over valgte produkter med thumbnail, pris og beskrivelse
Samlet pris
“Gennemfør køb”-knap
5. Tak for køb-side
Illustration og besked
“Handl videre”-knap
Designkrav
Brug Figma til at lave design
Hold layoutet simpelt og overskueligt
Brug 10 30 60 farve reglen.
Tænk i grid-layout og responsivt design (mobil og desktop)
 
Prototype
Når dit design er færdige, skal du:

Linke knapper og navigation sammen i Figma
Simulere klik på “Køb nu”, produktkort og navigation
Teste flowet fra forsiden → kategori → produkt → kurv → køb
Aflevering
Du skal aflevere:

Et Figma-link til dine wireframes og designs
En interaktiv prototype i Figma
 

se evt  denne figma wireframe [HER](https://www.figma.com/design/D0dr9f8isBgx8G71rDjofp/Untitled?node-id=1-2&t=IReVtI4jwFz7M0V0-1)




  

Kode dokumentation
Inden du begynder at kode, skal du lave flowcharts i FigJam for at få overblik over:

Brugerens interaktioner (fx klik på produkt, køb, navigation)
Dataflow mellem API, visninger og indkøbskurv
Modulernes funktioner og kommunikation
Kode struktur
beskriv dine javascript moduler og din scss opsætning.

Eksempel på strukturer
JavaScript Modulstruktur
brug ES Modules for at holde koden overskuelig og genanvendelig:

1. api.js
Håndterer alle API-kald til DummyJSON
Funktioner:
getProducts()
getCategories()
getProductById(id)
searchProducts(query)
2. view.js
Indeholder render-funktioner til DOM:
renderProductCard(product)
renderProductDetails(product)
renderCart(cartItems)
renderCategories(categories)
3. cart.js
Håndterer indkøbskurv-logik:
Tilføj/fjern produkter
Beregn samlet pris
Gem og hent fra localStorage
4. main.js
Entry point for appen
Initialiserer appen og loader data
SCSS Struktur
SCSS-filerne er opdelt i partials for bedre organisering:

scss/
_variables.scss → Farver, typografi, spacing
_mixins.scss → Genbrugelige mixins (fx media queries)
_header.scss → Styling af header
_footer.scss → Styling af footer
_product.scss → Produktkort og detaljer
_cart.scss → Indkøbskurv
_main.scss → Main-sektion og layout
style.scss → Importerer alle partials 
Opsummering
Denne struktur er kun til inspiration, men husk at din struktur skal sikre:

Klar separation af funktioner
Genbrugelig og vedligeholdbar kode
Let udvidelse af funktioner



  

Krav specifikationer
Teknologier du skal bruge
HTML5 til struktur
JavaScript (ES Modules) til funktionalitet
SCSS til styling
DummyJSON API til produktdata: https://dummyjson.com/docs
Figma og GitHub skal også anvendes.
Funktioner du skal implementere
1. Header
Logo og webshop-navn
Søgning (search bar)
Indkøbskurv-ikon med antal varer
2. Navigation
Hovedkategorier (vælg selv, fx: Home, Car, Clothing)
Når du holder musen over en kategori, vises en dropdown med underkategorier
Når en underkategori vælges, vises alle produkter i den kategori i main-sektionen
3. Main-sektion
Ved første load vises 3 tilfældige produkter
Produkterne vises som cards med:
Produktnavn
Pris
Kort beskrivelse
“Køb nu”-knap
4. Produktinteraktion
Klik på “Køb nu” → produktet tilføjes til kurven
Klik på et produktkort → detaljeret visning i main-sektionen
 
5. Detaljevisning
Viser alle produktinformationer
“Køb nu”-knap → tilføjer produktet til kurven
6. Indkøbskurv
Vises i main-sektionen
Liste over valgte produkter med:
Thumbnail
Kort beskrivelse
Pris
Samlet pris vises
Kurven gemmes i localStorage og loades ved page load
Ved køb:
Sendes data til serveren
Kurven tømmes
Vis en “Tak for dit køb”-besked med illustration og “Handl videre”-knap
7. Footer
Kontaktinfo
Adresse
Links til handelsbetingelser og bankinfo
Header og footer er statiske – de er altid synlige
Responsivt Design
Du skal lave enten:
En adaptiv version der tilpasser sig forskellige skærmstørrelser
Eller to versioner: én til PC og én til mobil
 
Prioritér dette først:
Udtræk og visning af produktdata via API
Menu og navigation
Design til storskærm