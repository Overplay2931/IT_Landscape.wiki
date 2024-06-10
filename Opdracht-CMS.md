## Korte samenvatting Wordpress:

Voor mijn opdracht in verband met CMS ga ik Wordpress gebruiken. Wordpress is een CMS waarbij de gebruiker makkelijk websites kan maken en beheren. Zijn grootste troef is dat het open source is en gratis te gebruiken. Het heeft ook veel opties tot het toevoegen van plugins en andere randsoftware, waardoor er veel mogelijkheden zijn op vlak van persoonlijke voorkeur en eventuele functies die je zelf wilt. Wordpress gebruikt de klassieke editor, waarbij de gebruiker ook ziet wat hij typt. Recent wordt er ook meer gebruik gemaakt van een block editor, wat betekend dat de site is opgebouwd uit blokken die individueel aanpasbaar zijn.

De achterliggende programmeertalen bij Wordpress zijn voornamelijk PHP, wat gebruikt wordt voor de website zelf. Ook wordt er gebruik gemaakt van MySql voor de achterliggende databases, en Javascript voor een dynamische site met effecten en animaties te maken.

**Bekende websites die WordPress gebruiken zijn onder andere**:

1. The New Yorker: Een bekende tijdschriftensite die WordPress gebruikt voor hun online publicaties.

2. BBC America: De website van de Amerikaanse tak van de British Broadcasting Corporation.

3. TechCrunch: Een toonaangevende technologie-nieuwswebsite.

4. The Walt Disney Company: De officiële bedrijfswebsite van Disney.

5. Sony Music: De website van Sony's muziekdivisie.

6. Microsoft: Misschien wel de bekendste van allemaal, de website van het grootste technologiebedrijf in de wereld.

## Stappen die ik ondernomen heb voor het opzetten van de cms in Docker:

### 1. Een Wordpress container opzetten in Docker aan de hand van Docker Compose: 

Bij deze stap zorgde ik er eerst voor dat ik een nieuwe map aanmaakte waarin ik het project zal opslagen, hiervoor gebruik ik het commando `mkdir wordpress` in Powershell. Ik doe dit persoonlijk in mijn map die ik voor IT Landscape lokaal op mijn pc heb staan. Hierna gebruik ik `cd wordpress` om te navigeren naar de juiste map.

### 2. De volgende stap is het aanmaken en runnen van een docker compose:

Ik open mijn IDE (VS Code in mijn geval) en maak in de juiste map het bestand "docker-compose.yml" aan. Hier in staat het volgende:

`version: "3" 
services:
  db:
    image: mysql:5.7
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: Admin
      MYSQL_DATABASE: WordpressDB
      MYSQL_USER: Robbe.Meys
      MYSQL_PASSWORD: Admin
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    restart: always
      - "8000:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: Robbe.Meys
      WORDPRESS_DB_PASSWORD: Admin
      WORDPRESS_DB_NAME: WordpressDB
    volumes:
      ["./:/var/www/html"]
volumes:
  mysql: {}`

### 3. Voer het commando `docker compose up -d` in PowerShell uit.

### 4. Eens de container opgezet is, navigeer je naar http://localhost:8000/. Hier zal je Wordpress verder kunnen opzetten.

### 5. Kies een taal voor de installatie

<img width="952" alt="Screenshot 2024-06-10 021454" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/924c56c9-08dd-446b-acc9-e89ebb6d2712">

### 6. Vul de nodige informatie in en druk op "Install Wordpress"

<img width="547" alt="Screenshot 2024-06-10 022046" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/402014ef-afff-46b2-907b-791cb6ef9625">

### 7. Log in op het inlogscherm met de eerder ingegeven gegevens. De installatie is voltooid!

### 8. Links voor extra hulp indien nodig:
https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-docker-compose, 
https://wpengine.com/resources/containers-clusters-wordpress/, 
https://www.youtube.com/watch?v=pYhLEV-sRpY, 
https://www.youtube.com/watch?v=gEceSAJI_3s

## Mijn CV-pagina:

### Hoe ben ik te werk gegaan?

**1. Ik voeg als bovenschrift mijn naam toe en een foto van mezelf**

<img width="959" alt="Screenshot 2024-06-10 023607" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/4a141139-1fdc-414c-9ffb-115405affaa7">

**2. Als tweede heb ik 2 tekstblokken toegevoegd, eentje met persoonlijke informatie over mij en de andere is een kleine, korte samenvatting van wie ik ben.**

<img width="959" alt="Screenshot 2024-06-10 024642" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/ae1817f0-a36e-459e-8a05-a2d36e9f5224">

**3. Als derde heb ik 2 blokken tekst toegevoegd, één over mijn werkervaring en één over mijn genoten opleidingen**

<img width="959" alt="Screenshot 2024-06-10 030701" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/50b6e912-1e1f-4a1e-8c47-0279c3137e3d">

**4. Als vierde heb ik een blok met al mijn vaardigheden toegevoegd**

<img width="955" alt="Screenshot 2024-06-10 035115" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/04017264-fec8-42f8-8d3c-752e04edd706">

**5. Als vijfde en laatste heb ik een blok toegevoegd waarin mijn taalvaardigheid besproken wordt**
 
<img width="956" alt="Screenshot 2024-06-10 035137" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/bac55e00-5cc5-4215-8703-6f46462a5c22">

### Complete CV op website:

<img width="736" alt="Screenshot 2024-06-10 035639" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/8dc097e2-bb31-4b54-b97b-388a2cd4a5ae">
<img width="728" alt="Screenshot 2024-06-10 035806" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/a618b2ea-1528-4fb4-a1ef-4cad40e0258b">
<img width="730" alt="Screenshot 2024-06-10 035847" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/696ea933-7663-442f-ae3c-dba384416d08">
<img width="733" alt="Screenshot 2024-06-10 035926" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/fe2d9d9d-fe57-482c-b2d3-8582d617e716">
<img width="734" alt="Screenshot 2024-06-10 040020" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/a9850127-c539-4074-9ce1-f053c9dae627">
<img width="722" alt="Screenshot 2024-06-10 040122" src="https://github.com/Overplay2931/IT_Landscape/assets/153774819/920d8c3e-692e-4660-8a9a-a91213df4dc6">
